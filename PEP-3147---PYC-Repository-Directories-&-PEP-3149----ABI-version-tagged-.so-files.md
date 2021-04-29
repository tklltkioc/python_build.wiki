# PEP3147-背景
CPython将其源代码编译为“字节代码”，并且出于性能方面的考虑，只要源文件发生更改，它都会在文件系统上缓存该字节代码。由于可以绕过编译阶段，因此可以更快地加载Python模块。当您的源文件是foo.py时，CPython将字节代码缓存在源代码 旁边的foo.pyc文件中。

字节代码文件包含两个32位的大端数字，后跟经过编组的[2]代码对象。32位数字表示**一个幻数和一个时间戳**。每当Python更改字节码格式时（例如，通过向其虚拟机添加新的字节码），幻数都会更改。这样可以确保为早期版本的VM构建的pyc文件不会引起问题。时间戳用于确保pyc文件与创建它的py文件匹配。当幻数或时间戳不匹配时，将重新编译py文件并写入新的pyc文件。

实际上，众所周知，pyc文件在Python主要版本之间不兼容。读取Python源代码中的[import.c](http://svn.python.org/view/python/branches/py3k/Python/import.c?view=markup "import.c")可以证明，在最近的内存中，每个新的CPython主发行版都增加了pyc幻数。
# 基本原理
Linux发行版（例如Ubuntu [4]和Debian [5]）同时向其用户提供了多个Python版本。例如，Ubuntu 9.10 Karmic Koala用户可以安装Python 2.5、2.6和3.1，其中Python 2.6是默认设置。

这将导致系统安装的第三方Python源文件发生冲突，因为单次打包不能为多个Python版本编译一个Python源文件。当Python找到一个幻数不匹配的pyc文件时，它会退回到重新编译源代码的较慢过程。因此，如果您的系统安装了 /usr/share/python/foo.py，则两个不同版本的Python将争夺pyc文件，并在每次编译源代码时对其进行重写。（标准库不受此影响，因为在此发行版中安装了多个版本的stdlib 。）

此外，为了减轻这些发行版对操作系统打包程序的负担，发行包不包含Python版本号[6]；它们在系统上安装的所有Python版本之间共享。将Python版本号放入软件包中将是维护的噩梦，因为每次添加或从发行版中删除新的Python版本时，所有软件包及其依赖项都必须更新。由于可用的软件包数量众多，因此无法进行大量工作。

由于这些发行版无法共享pyc文件，因此已开发出精心制作的机制，以将生成的pyc文件放置在非共享位置，同时仍共享源代码。

# python执行
当Python搜索要导入的模块时（例如foo），它可能会发现以下几种情况之一。根据当前的Python规则，“匹配pyc”表示幻数与当前解释器的幻数匹配，并且源文件的时间戳与pyc文件中的时间戳完全匹配。

## 案例0：The steady state
当要求Python导入模块foo时，将在sys.path中搜索 foo.py文件（或foo包）。如果找到，Python会查看是否存在匹配的__pycache __ / foo.magic.pyc文件，如果存在，则将加载该pyc文件。

## 案例1：第一次导入
当Python找到foo.py时，如果缺少__pycache __ / foo.magic.pyc 文件，Python将创建该文件，并在必要时创建 __pycache__目录。Python将解析并字节编译foo.py文件，并将字节码保存在 __pycache __ / foo.magic.pyc中。

## 案例2：第二次导入
当要求Python 第二次导入模块foo（当然是通过其他过程）时，它将再次 沿sys.path搜索foo.py文件。当Python找到foo.py文件时，它将查找匹配的__pycache __ / foo.magic.pyc并找到它，然后读取字节码并照常继续。

## 案例3：__pycache __ / foo.magic.pyc没有源文件
可能以某种方式删除了foo.py文件，而将缓存的pyc文件保留在文件系统上。如果存在 __pycache __ / foo.magic.pyc文件，但用于创建该文件的foo.py文件不存在，则当要求导入foo时，Python将引发ImportError。换句话说，除非源文件存在，Python不**会从缓存目录**中导入pyc文件。

## 案例4：旧版pyc文件和无源导入
当源文件旁边存在Python时，它将忽略所有旧的pyc文件。换句话说，如果foo.py文件旁边存在 foo.pyc文件，则在所有情况下pyc文件都将被忽略

为了继续支持无源代码分发，如果缺少源文件，Python将导入一个单独的pyc文件（如果该文件位于源文件所在的位置）。

## 案例5：只读文件系统
如果源位于只读文件系统上，或者 无法以其他方式写入__pycache__目录或pyc文件，则所有相同规则都适用。当__pycache__恰巧以不允许写入包含pyc文件的权限写入时，也是如此。

## 流程图：
![](/uploads/blog/202009/attach_16361c26defc8fa7.png)

## __file__
在Python3导入模块时，其__file__属性指向其源py文件（在Python 2中，指向pyc文件）。软件包的__file__指向的py文件是__init__.py文件。例如：

```python
>>> import foo
>>> foo.__file__
'foo.py'
# baz is a package
>>> import baz
>>> baz.__file__
'baz/__init__.py'
```
![](/uploads/blog/202009/attach_16361ca8d8c335e7.png)

该PEP提出向模块添加__cached__属性，该属性将始终指向已读取或写入的实际pyc文件。当环境变量 $ PYTHONDONTWRITEBYTECODE设置，或-B给出选项，或者如果源存在于一个只读文件系统，那么__cached__ 属性将指向位置的PYC文件将被写入，如果它不存在。当然，此位置的路径中包含__pycache__子目录。

对于不支持pyc文件的替代Python实现，__cached__属性可能指向任何有意义的信息。例如在Jython上，这可能是模块的.class文件：__pycache __ / foo.jython-32.class。一些实现可能使用多个编译文件来创建模块，在这种情况下 __cached__可能是一个元组。__cached__的确切内容是特定于Python实现的。

建议在无法计算出任何合理值时，实现应将__cached__属性设置为None。

## 十六进制magic tag（未执行）
__pycache__目录内的pyc文件的文件名中包含magic tag。这些是导入程序使用的实际magic tag的助记符标记。本可以使用二进制幻数的十六进制表示形式作为唯一标识符。例如，在Python 3.2中：

```python
>>> from binascii import hexlify
>>> from imp import get_magic
>>> 'foo.{}.pyc'.format(hexlify(get_magic()).decode('ascii'))
'foo.580c0d0a.pyc'
```
![](/uploads/blog/202009/attach_16361c76bb804284.png)

但是，这交互并不是特别友好，因此在3147中提出了magic标签。


# PEP3149-基本原理
Linux发行版（如Ubuntu [3]和Debian [4]）同时向其用户提供了多个Python版本。为了在可用的Python版本之间尽可能多地共享，发行版将第三方软件包模块（.pyc和.so文件）安装到`/usr/share/pyshared`中，并从`/usr/lib/pythonX.Y/`符号链接至相应的dist-packages。之所以存在符号链接，是因为在PEP 3147之前的版本（即<Python 3.2）中，由各种已安装的Python进行字节编译而产生的.pyc文件将相互冲突。

对于大于等于3.2的Python版本，可以共享所有纯Python软件包，因为.pyc文件将不再导致文件系统命名冲突。消除这些符号链接可使Python发行版更简单，更强大。
# 共享库
共享库扩展也会出现类似情况。因为扩展模块通常被命名为foo.so的foo扩展模块，所以如果为多个Python版本提供foo，这些扩展模块也将发生冲突。

另外，由于同一Python版本的不同配置/编译选项可能导致将不同的ABI呈现给扩展模块。例如，在POSIX系统上，配置选项--with-pydebug，-- with-pymalloc和 --with-wide-unicode都会更改ABI。建议在.so扩展模块文件的文件名中编码构建时选项。


共享库文件名中必须包含以下信息：
1.Python实现（例如cpython，pypy，jython等）
2.语言解释器的主要和次要版本号

在Python 3.2中，默认情况下，configure启用--with-pymalloc，因此共享库文件名将显示为foo.cpython-32m.so。同时启用其他两个标志时，文件名则为 foo.cpython-32dmu.so。

当使用默认标志集配置Python时，PEP 384的初始实现将在导入扩展模块foo（按此顺序）时搜索以下文件名：

```python
foo.cpython-XYm.so
foo.abi3.so
foo.so
```

不要与扩展模块共享软件包