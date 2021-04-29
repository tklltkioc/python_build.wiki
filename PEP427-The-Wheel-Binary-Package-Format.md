# 基本概念
Python需要一种比sdist更易安装的软件包格式。Python的sdist包由distutils和setuptools构建系统定义，并需要它们运行任意代码来构建和安装并重新编译代码，以便可以将其安装到新的virtualenv中。这种混合构建安装的系统速度慢，难以维护，并且阻碍了构建系统和安装程序的创新。
# 安装
## Unpack
1.解析distribution-1.0.dist-info / WHEEL。
2.检查安装程序是否与Wheel-Version兼容。如果次要版本较大，则发出警告；如果主版本较大，则中止。
3.如果Root-Is-Purelib =='true'，则将存档解压缩到purelib（站点程序包）中。
4.否则，将归档文件解压缩到platlib（站点程序包）中。
## Spread
1.解压缩的存档包括distribution-1.0.dist-info /和（如果有数据）distribution-1.0.data/。
2.将distribution-1.0.data/的每个子树移到其目标路径。distribution-1.0.data/的每个子目录 是目标目录字典中的键，例如 distribution-1.0.data/(purelib|platlib|headers|scripts|data）。最初支持的路径来自 distutils.command.install。
3.如果适用，请更新以＃！python开头的脚本以指向正确的解释器。
4.使用安装的路径更新distribution-1.0.dist-info / RECORD。
5.删除空的distribution-1.0.data目录。
6.将所有已安装的.py编译为.pyc。（即使RECORD中未提及，卸载程序也应该足够聪明以删除.pyc。）
# 文件格式
## 文件名约定
wheel文件名 {distribution}-{version}(-{build tag})?-{python tag}-{abi tag}-{platform tag}.whl

## distribution
Distribution name, e.g. 'django', 'pyramid'.
## version
Distribution version, e.g. 1.0.
## build tag
可选的内部版本号，必须以数字开头。如果两个wheel的版本相同，则选择一个。如果未指定，则排序为空字符串，否则将初始数字排序为数字，其余按字典顺序排序。
## language implementation and version tag
E.g. 'py27', 'py2', 'py3'.
## abi tag
E.g. 'cp33m', 'abi3', 'none'.
## platform tag
E.g. 'linux_x86_64', 'any'.

扩展名之前文件名的最后三个组成部分称为“兼容性标记”。兼容性标签表示软件包的基本解释程序要求，并在[PEP 425](https://www.python.org/dev/peps/pep-0425 "PEP425")中进行了详细说明。
# 文件内容
wheel文件的内容，其中{distribution}被替换为包的名称，例如beaglevote，而{version}被替换为其版本，例如1.0.0，其内容包括：

1./（档案的根目录）包含所有要安装 在WHEEL中指定的purelib或platlib中的文件。 purelib和 platlib通常都是site-packages。

2.{distribution}-{version} .dist-info /包含元数据。

3.{distribution}-{version} .data /为尚未覆盖的每个非空安装方案密钥包含一个子目录，该子目录名称是安装路径字典的索引（例如 data， scripts， include， purelib， platlib） 。

4.Python脚本必须出现在脚本中并以b'＃！python'开头， 以便在安装时享受脚本包装器的生成和 ＃！python的重写。他们可能没有任何扩展名。

5.{distribution}-{version} .dist-info / METADATA是Metadata版本1.1或更高格式的元数据。

6.{distribution}-{version} .dist-info / WHEEL是有关存档本身的元数据，使用相同的基本键：值格式：

```shell
Wheel-Version: 1.0
Generator: bdist_wheel 1.0
Root-Is-Purelib: true
Tag: py2-none-any
Tag: py3-none-any
Build: 1
Install-Paths-To: wheel/_paths.py  //PEP 491
Install-Paths-To: wheel/_paths.json //PEP 491
PEP 491:Install-Paths-To是相对于归档的位置，将被安装方案中每个类别的安装时间路径覆盖,可能出现0次或更多次。
```
7.Wheel-Version是Wheel规格的版本号。

8.Generator是生成档案的软件的名称和版本（可选）。

9.如果将归档文件的顶级目录安装到purelib中，则 Root-Is-Purelib为true；否则，为true。否则，应将根目录安装到platlib中。

10.标签是方向盘的扩展兼容性标签；在示例中，文件名将包含py2.py3-none-any。

11.内部版本号是内部版本号，如果没有内部版本号，则将其省略。

12.如果Wheel-Version大于其支持的版本，则车轮安装程序应发出警告，如果Wheel-Version的主要版本大于其支持的版本，则车轮安装程序将失败。

13.Wheel是一种旨在跨多个Python版本工作的安装格式，通常不包含.pyc文件。

14.Wheel不包含setup.py或setup.cfg。

此版本的wheel规范基于distutils安装方案，并且未定义如何将文件安装到其他位置。该布局提供了现有wininst和egg二进制格式提供的功能的超集。

# wheel vs .egg
1.Wheel是一种安装格式；.egg可以import。Wheel不需要包含.pyc，并且与特定的Python版本或实现的联系也较少。Wheel可以安装使用先前版本的Python构建的（纯Python）软件包。
2.Wheel使用.dist-info目录；egg使用.egg-info。
3.对于当今的多实现世界，Wheel具有更丰富的文件命名约定。单个Wheel文件可以表明其与许多Python语言版本和实现，ABI和系统体系结构的兼容性。从历史上看，ABI特定于CPython版本，为稳定的ABI做好准备。
4.Wheel低失效性。第一个Wheel实现bdist_wheel始终生成egg-info，然后将其转换为.whl。也可以转换现有的egg和bdist_wininst发布包。
5.Wheel版本化。每个wheel文件都包含wheel规范的版本及其打包的实现。
6.Wheel是对其他Python的引用。
# FAQ:
## “purelib”与“platlib”的关系如何？
Wheel保留了“ purelib”与“ platlib”的区别，这在某些平台上很重要。例如，Fedora将纯Python软件包安装到'/usr/lib/pythonX.Y/site-packages'，将依赖于平台的软件包安装到'/usr/lib64/pythonX.Y/site-packages'。

在其所有文件都位于{name}-{version} .data / purelib中的带有“ Root-Is-Purelib：false”的轮子等同于在根目录中具有相同文件的带有“ Root-Is-Purelib：true”的轮子。 ，并且将文件同时包含在“ purelib”和“ platlib”类别中是合法的。

在实践中，根据是否为纯Python，车轮应仅具有“ purelib”或“ platlib”之一，并且这些文件应位于根目录下，并为“ Root-is-purelib”提供适当的设置。