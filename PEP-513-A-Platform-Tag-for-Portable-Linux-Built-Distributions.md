# 基本概念
当前，用于Windows和OS X的二进制Python扩展的分发非常简单。开发人员和打包人员构建轮子[1] [2]，这些轮子被分配了诸如win32或macosx_10_6_intel之类的平台标签，并将这些轮子上传到PyPI。用户可以使用诸如pip之类的工具下载并安装这些轮子。

对于Linux，情况要复杂得多。通常，在一个Linux发行版上构建的已编译Python扩展模块将无法在其他Linux发行版上运行，甚至无法在运行相同Linux发行版且安装了不同系统库的不同机器上运行。

使用PEP 425平台标签[3]的构建工具不会跟踪有关特定Linux发行版或已安装系统库的信息，而是会为所有轮子分配过于模糊的linux_i686或linux_x86_64标签。由于存在这种歧义，因此无法期望在一台计算机上编译的带有Linux标签的构建发行版可以在另一台计算机上正常工作，因此，PyPI不允许为Linux上传车轮。

如果可以编译适用于任何 Linux系统的wheel软件包，将是理想的选择。但是，由于Linux系统的多样性-从PC到Android到带有自定义libc的嵌入式系统-总体上不能保证这一点。

相反，我们定义了内核+核心用户空间ABI的标准子集，该子集在实践中足够兼容，因此符合该标准的软件包将在许多 linux系统上工作，包括基本上所有常用的桌面和服务器发行版。我们之所以知道这一点，是因为有些公司已经在分发​​适用于Linux的此类广泛可移植的预编译Python扩展模块，例如Enthought with Canopy [4]和Continuum Analytics with Anaconda [5]。

基于从这些公司那里获得的兼容性经验，我们因此定义了供二进制Python轮子使用的基准manylinux1平台标签，并介绍了初步工具的实现，以帮助构建这些manylinux1轮子。
# Linux间二进制不兼容的主要原因
为了正确定义一个标准，以确保满足该规范的轮包可以在许多 Linux平台上运行，有必要了解根本原因，而这些原因通常会阻止预编译二进制文件在Linux上的可移植性。两个主要原因是依赖于用户系统上不存在的共享库，以及依赖于某些核心库（例如glibc）的特定版本。

## 外部共享库
大多数台式机和服务器linux发行版都带有系统软件包管理器（示例包括基于Debian的系统上的APT，基于RPM的系统上 的yum和Arch linux上的pacman），该软件包负责管理安装到系统的共享库的安装。目录，例如/ usr / lib。大多数非平凡的Python扩展将依赖于这些共享库中的一个或多个，因此仅在用户具有适当的库（及其适当版本），或者使用其软件包管理器安装或通过以下方式手动安装的系统上才能正常运行：设置某些环境变量，例如LD_LIBRARY_PATH 通知运行时链接程序依赖的共享库的位置。

## 核心共享库的版本控制
即使Python扩展模块的开发人员希望不使用任何外部共享库，这些模块通常也会对GNU C库glibc具有动态运行时依赖性。尽管有可能，但是静态链接glibc通常不是一个好主意，因为无法从静态链接glibc的代码中调用某些重要的C函数（例如dlopen（））。实际上，在运行时共享库​​对系统提供的glibc的依赖是不可避免的。

GNU C库的维护者遵循严格的符号版本控制方案，以实现向后兼容。这样可确保针对较早版本的glibc编译的二进制文件可以在具有较新glibc的系统上运行。相反通常是不正确的-在较新的Linux发行版上编译的二进制文件往往依赖于glibc中的版本化功能，而这些功能在旧系统上不可用。

通常，这可以防止在最新的Linux发行版中编译的轮子无法移植

wheel必须（a）都包含二进制可执行文件和仅链接到具有以下列表中包含的SONAME的库的编译代码 ：
```shell
libpanelw.so.5
libncursesw.so.5
libgcc_s.so.1
libstdc++.so.6
libm.so.6
libdl.so.2
librt.so.1
libc.so.6
libnsl.so.1
libutil.so.1
libpthread.so.0
libresolv.so.2
libX11.so.6
libXext.so.6
libXrender.so.1
libICE.so.6
libSM.so.6
libGL.so.1
libgobject-2.0.so.0
libgthread-2.0.so.0
libglib-2.0.so.0
```
（b）在包含系统软件包管理器提供的这些库版本的普通CentOS 5.11以上系统上工作。
在基于Debian的系统上，这些库由软件包提供。

```shell
libncurses5 libgcc1 libstdc ++ 6 libc6 libx11-6 libxext6
libxrender1 libice6 libsm6 libgl1-mesa-glx libglib2.0-0
```
在基于RPM的系统上，这些库由软件包提供。

```shell
ncurses libgcc libstdc ++ glibc libXext libXrender
libICE libSM mesa-libGL glib2
```
## UCS-2（16bit） vs UCS-4（32bit） builds
例如，针对ucs4 CPython 构建的轮子的名称可能类似于：
```shell
PKG-VERSION-cp27-cp27mu-manylinux1_x86_64.whl
                 ^^^^^^ Good!
```
针对ucs2 ABI 构建的轮子的名称可能像这样:
```shell
PKG-VERSION-cp27-cp27m-manylinux1_x86_64.whl
                 ^^^^^ Okay!
```
但是，永远不要拥有这样的名称：
```shell
PKG-VERSION-cp27-none-manylinux1_x86_64.whl
                 ^^^^ BAD! Don't do this!
```
该wheel要求同时兼容两者 UCS2和UCS4构建，这是不好的。
## 安全隐患
在Linux中依赖于集中式库的优点之一是可以在系统范围内部署错误修正和安全更新，并且在更新基础库时，依赖于这些库的应用程序将自动感受到这些补丁的影响。这对于通过网络或密码进行通信的程序包中的安全更新可能特别重要。

通过PyPI分发的许多Linux1轮子捆绑了像OpenSSL这样的安全关键库，因此将负责及时更新以响应所披露的漏洞和补丁。这与Windows上二进制轮子分布的安全性问题非常相似，因为该平台缺少系统软件包管理器，因此通常捆绑它们的依赖项。特别是，由于缺少稳定的ABI，因此无法将OpenSSL包含在manylinux1配置文件中。
# 安装程序的平台检测
实践中可能会出现潜在的不兼容性的四个主要来源：

1.最终，将来可能会存在破坏与此配置文件兼容性的发行版（例如，如果配置文件中的库之一以向后不兼容的方式更改其ABI）
2.太旧的Linux发行版（例如RHEL 4）
3.不使用glibc的 Linux发行版（例如，基于musl libc的 Alpine Linux 或Android）

为了解决这些问题，我们提出了两种方法。
1：通过安装名为_manylinux的模块并设置其manylinux1_compatible属性来完成的。如果分发者确实添加了此模块，则他们应该将其添加到lib标准库中，而不是 site-packages，因为标准库是由virtualenvs继承的，而site-packages通常不是。
2:建议简单可靠的方法来检查glibc的存在和版本：
```python
def is_manylinux1_compatible():
    # Only Linux, and only x86-64 / i686
    from distutils.util import get_platform
    if get_platform() not in ["linux-x86_64", "linux-i686"]:
        return False

    # Check for presence of _manylinux module
    try:
        import _manylinux
        return bool(_manylinux.manylinux1_compatible)
    except (ImportError, AttributeError):
        # Fall through to heuristic check below
        pass

    # Check glibc version. CentOS 5 uses glibc 2.5.
    return have_compatible_glibc(2, 5)

def have_compatible_glibc(major, minimum_minor):
    import ctypes

    process_namespace = ctypes.CDLL(None)
    try:
        gnu_get_libc_version = process_namespace.gnu_get_libc_version
    except AttributeError:
        # Symbol doesn't exist -> therefore, we are not linked to
        # glibc.
        return False

    # Call gnu_get_libc_version, which returns a string like "2.5".
    gnu_get_libc_version.restype = ctypes.c_char_p
    version_str = gnu_get_libc_version()
    # py2 / py3 compatibility:
    if not isinstance(version_str, str):
        version_str = version_str.decode("ascii")

    # Parse string and check against requested version.
    version = [int(piece) for piece in version_str.split(".")]
    assert len(version) == 2
    if major != version[0]:
        return False
    if minimum_minor > version[1]:
        return False
    return True
```
对于库兼容性检查，我们还考虑了更为详尽的检查（例如，检查内核版本，搜索并检查manylinux1配置文件中列出的所有单个库的版本 等）。