# 基本概念
“ python setup.py bdist”在PyPy和CPython上会生成相同的文件名，但是归档文件不兼容，这使得在同一文件夹或索引中共享已构建的发行版不方便。相反，构建的发行版应具有文件命名约定，该约定应包含足够的信息来确定特定存档是否与特定实现兼容。

先前的努力来自CPython是唯一重要的实现，而ABI与Python语言版本相同的时代。该规范通过将Python实现，语言版本，ABI和平台作为一组标记包括在内，对旧方案进行了改进。

通过将其支持的标签与发行版列出的标签进行比较，安装程序可以做出是否下载特定内置发行版的明智决定，而不必读取其完整的元数据。
# 概览
标签格式：{python tag}-{abi tag}-{platform tag}
## python tag
Python标记指示分发所需的实现和版本。主要的实现有缩写的代码，最初是：

py：通用Python（不需要特定于实现的功能）
cp：CPython
ip：IronPython
pp：PyPy
jy：Jython
其他Python实现应使用sys.implementation.name。

版本是py_version_nodot。CPython没有点，但是如果需要一个点，则使用下划线_代替。PyPy应该在这里使用自己的版本pp18，pp19。

对于许多纯Python发行版，该版本可以只是主要版本2或3 py2，py3。

重要的是，主要版本，只有标签，如PY2和PY3不能简写PY20和py30。相反，这些标签意味着打包程序有意释放了兼容跨版本的发行版。

单一来源的Python 2/3兼容发行版可以使用复合标签py2.py3。请参阅下面的压缩标签集。
## abi tag
ABI标签指示任何随附的扩展模块需要哪个Python ABI。对于特定于实现的ABI，实现的缩写与Python Tag相同，例如cp33d将是带有调试功能的CPython 3.3 ABI。

CPython稳定的ABI 与共享库后缀中的abi3一样。

使用非常不稳定的ABI的实现可能会使用源代码修订版的SHA-256哈希和编译器标志等的前6个字节（作为8个base64编码的字符），但是可能不需要分配二进制发行版。每个实施的社区可以决定如何最好地使用ABI标签。

--with-pydebug (flag: d )
--with-pymalloc (flag: m )
--with-wide-unicode (flag: u )

## platform tag
该平台标记只是distutils.util.get_platform（）与所有连字符-和时间。下划线_代替。

win32的
linux_i386
linux_x86_64

## 使用
建议安装程序在默认情况下尝试选择功能最完备的内置发行版（最特定于安装环境的一种），然后回退为较早的Python版本发布的纯Python版本。还建议安装程序提供一种方法来配置和重新排列允许的兼容性标签列表；例如，用户可能只接受* -none-any标记，仅下载广告为纯Python的内置软件包。

另一个理想的安装程序功能可能是包括“如果可能的话，从源代码重新编译”，这比某些兼容但传统的预构建选项更可取。

此示例列表适用于在linux_x86_64系统上在CPython 3.3下运行的安装程序。从优先级最高（为当前版本的Python构建的具有编译扩展模块的发行版）到优先级最低（由旧版本的Python构建的纯Python发行版）的顺序为：
1. cp33-cp33m-linux_x86_64
2.cp33-abi3-linux_x86_64
3.cp3-abi3-linux_x86_64
4.cp33-none-linux_x86_64 *
5.cp3-none-linux_x86_64 *
6.py33-none-linux_x86_64 *
7.py3-none-linux_x86_64 *
8.cp33-none
9.cp3-none-any
10.py33-none-any
11.py3-none-any
12.py32-none-any
13.py31-none-any
14.py30-none-any

# FAQ:
## 为什么在参考实现中ABI标签（第二个标签）有时“不存在”？
由于Python 2没有通向SOABI的简便方法（该概念来自Python 3的较新版本），因此在撰写本文时的参考实现猜测为“无”。理想情况下，它将检测到“ py27（d | m | u）”，类似于较新版本的Python，但与此同时，“无”是说“不知道”的足够好方法。