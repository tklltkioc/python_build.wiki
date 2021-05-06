# virtualenv
virtualenv可用于创建独立的 Python 环境，仅创建一个包含项目所必须要的执行文件。
```shell
pip install virtualenv
//安装虚环境软件库
virtualenv env
//创建名称为 env 的虚拟环境，-p后跟python链接地址，which python
virtualenv -p /usr/local/bin/python3 env
//选择 Python 解释器
virtualenv --no-site-packages [虚拟环境名称]
//无依赖创建虚环境,适用16.7.10之前版本
cd env
source ./bin/activate
//启动虚拟环境
deactivate
//退出虚拟环境
rm -rf venv/
//删除虚拟环境
```
# 查看pypi三方库依赖
查看命令输出的 Requires 和 Required-by
```shell
pip show pkg_name
无依赖安装
pip install --no-deps pkg_name
```
显示所有的依赖包及其子包

```shell
pip install pipdeptree
pipdeptree -p pkg_name
# 输出依赖文件
pipdeptree -w silence -e pipdeptree > pipdeptree.txt
```
# vim常用命令之多行注释和多行删除
## 多行注释：
  1). 首先按esc进入命令行模式下，按下Ctrl + v，进入列（也叫区块）模式;
  2). 在行首使用上下键选择需要注释的多行;
  3). 按下键盘（大写）“I”键，进入插入模式；
  4). 然后输入注释符（“//”、“#”等）;
  5). 最后按下“Esc”键。 注：在按下esc键后，会稍等一会才会出现注释，不要着急~~时间很短的
## 删除多行注释：
  1). 首先按esc进入命令行模式下，按下Ctrl + v, 进入列模式;
  2). 选定要取消注释的多行;
  3). 按下“x”或者“d”. 注意：如果是“//”注释，那需要执行两次该操作，如果是“#”注释，一次即可
## 多行删除

 1).首先在命令模式下，输入“：set nu”显示行号；
 2).通过行号确定你要删除的行； 3.命令输入“：32,65d”,回车键，32-65行就被删除了，很快捷吧
  如果无意中删除错了，可以使用‘u’键恢复（命令模式下） 

## 其他方法介绍：

方法一：
单行删除，：1（待删除行）d
多行删除 ，：1,10d
方法二：
光标所在行，dd
光标所在行以下的N行，Ndd
### 复制：
方法1：
光标放到第6行，
输入：2yy
光标放到第9行，
输入：p
此方法适合复制少量行文本的情况，复制第6行（包括）下面的2行数据，放到第9行下面。
方法2：
命令行模式下输入
6,9 co 12
复制第6行到第9行之间的内容到第12行后面。
### 替换
全局替换，无需确认
 %s/old/new/g
全局替换，需要逐个确认
 %s/old/new/c
### vim操作大全
![](/uploads/blog/202104/attach_16777c4e4f47586f.png)
# shell
去除以//开头的注释。这里需要注意的是，注释行未必就以//作为开头，可能N个空格之后才开始的的//，所以匹配时需要加上上面的^\s*放在开头
```shell
find . -name "*.java"|xargs cat|grep -v -e ^$ -e ^\s*\/\/.*$|wc -l
```
–递归查找目录下含有该字符串的所有文件
```shell
grep -rn "data_chushou_pay_info" /home/hadoop/nisj/automationDemand/
```

–查找当前目录下后缀名过滤的文件
grep -Rn “data_chushou_pay_info” *.py

–当前目录及设定子目录下的符合条件的文件
grep -Rn “data_chushou_pay_info” /home/hadoop/nisj/automationDemand/ *.py

–结合find命令过滤目录及文件名后缀

```shell
find /home/hadoop/nisj/automationDemand/ -type f -name '*.py'|xargs grep -n 'data_chushou_pay_info'
```
```shell
find /home/hadoop/nisj/automationDemand/ -type f -name '*.py'|xargs grep -n 'data_chushou_pay_info'
```
# 查看 CPU 的型号
```shell
cat /proc/cpuinfo | grep 'model name' | sort | uniq
输出:
model name	: Intel(R) Xeon(R) CPU E7-4820 v2 @ 2.00GHz
```
# 查看 CPU 颗数
实际Server中插槽上的CPU个数, 物理cpu数量，可以数不重复的 physical id个数。
```shell
cat /proc/cpuinfo | grep 'physical id' | sort | uniq | wc -l
输出:
2
```
# 查看 CPU 核数
一颗CPU上面能处理数据的芯片组的数量。
```shell
cat /proc/cpuinfo |grep "cores"|uniq|awk '{print $4}'
输出:
10
```
# 逻辑 CPU 核数
一般情况，我们认为一颗cpu可以有多核，加上intel的超线程技术(HT), 可以在逻辑上把一个物理线程模拟出两个线程来使用，使得单个核心用起来像两个核一样，以充分发挥CPU的性能，

逻辑CPU数量=物理cpu数量 x cpu cores 这个规格值 x 2(如果支持并开启超线程)。

top命令查询出来的就是逻辑CPU的数量。
```shell
cat /proc/cpuinfo |grep "processor"|wc -l
输出:
40
```
# rpm包
## 安装
```shell
rpm -i your-package.rpm
```
其中your-package.rpm是你要安装的rpm包的文件名，一般置于当前目录下。
## 查看
### 一：系统安装的包
rpm -qa 列出所有安装过的包
如果要查找所有安装过的包含某个字符串sql的软件包
```shell
rpm -qa |grep sql
```
### 二：安装的路径
```shell
rpm -ql 包名
rpm -qa --qf "%{N}-%{V}-%{R}\ t\ t%{ARCH} \ n" | grep noarc
```
### 三：一个rpm包中包含那些文件
一个没有安装过的软件包，使用rpm -qlp ****.rpm
一个已经安装过的软件包，还可以使用rpm -ql ****.rpm
### 四：如何获取关于一个软件包的版本，用途等相关信息
一个没有安装过的软件包，使用rpm -qip ****.rpm
一个已经安装过的软件包，还可以使用rpm -qi ****.rpm
### 五：某个程序是哪个软件包安装的，或者哪个软件包包含这个程序
```shell
rpm -qf `which 程序名` 返回软件包的全名
rpm -qif `which 程序名` 返回软件包的有关信息
rpm -qlf `which 程序名` 返回软件包的文件列表
```
注意，这里不是引号，而是`，就是键盘左上角的那个键。
也可以使用rpm -qilf，同时输出软件包信息和文件列表
### 六：某个文件是哪个软件包安装的，或者哪个软件包包含这个文件
注意，前一个问题中的方法，只适用与可执行的程序，而下面的方法，不仅可以
用于可执行程序，也可以用于普通的任何文件。前提是知道这个文件名。
首先获得这个程序的完整路径，可以用whereis或者which，然后使用rpm -qf例如：
```shell
whereis ftptop
ftptop: /usr/bin/ftptop /usr/share/man/man1/ftptop.1.gz
rpm -qf /usr/bin/ftptop
proftpd-1.2.8-1
rpm -qf /usr/share/doc/proftpd-1.2.8/rfc/rfc0959.txt
proftpd-1.2.8-1
```

### 问题：软件包文件名中的i386,i686是什么意思
rpm软件包的文件名中，不仅包含了软件名称，版本信息，还包括了适用的硬件架构 的信息。
i386指这个软件包适用于intel 80386以上的x86架构的计算机(AI32)
i686指这个软件包适用于intel 80686以上(奔腾pro以上)的x86架构的计算机(IA32) noarch指这个软件包于硬件架构无关，可以通用。
i686软件包的程序通常针对CPU进行了优化，所以，向后兼容比较用以，i386的包在x86机器上都可以用。向前一般不兼容。不过现在的计算机，奔腾pro以下的CPU已经很少用，通常配置的机器都可以使用i686软件包
# grep
--递归查找目录下含有该字符串的所有文件
grep -rn "data_chushou_pay_info"  /home/hadoop/nisj/automationDemand/
 
--查找当前目录下后缀名过滤的文件
grep -Rn "data_chushou_pay_info" *.py
 
--当前目录及设定子目录下的符合条件的文件
grep -Rn "data_chushou_pay_info" /home/hadoop/nisj/automationDemand/ *.py
 
--结合find命令过滤目录及文件名后缀
```shell
find /home/hadoop/nisj/automationDemand/ -type f -name '*.py'|xargs grep -n 'data_chushou_pay_info'
```
最终的：【find /home/hadoop/nisj/automationDemand/ -type f -name '*.py'|xargs grep -n 'data_chushou_pay_info'】比较满足查询的要求。

Grep选项：
* : 表示当前目录所有文件，也可以是某个文件名
-r 是递归查找
-n 是显示行号
-R 查找所有文件包含子目录
-i 忽略大小写

有意思的命令行参数：
grep -i pattern files ：不区分大小写地搜索。默认情况区分大小写
grep -l pattern files ：只列出匹配的文件名,不列出路径
grep -L pattern files ：列出不匹配的文件名
grep -w pattern files ：只匹配整个单词，而不是字符串的一部分（如匹配‘magic’，而不是‘magical’）
grep -C number pattern files ：匹配的上下文分别显示[number]行
grep pattern1 | pattern2 files ：显示匹配 pattern1 或 pattern2 的行
grep pattern1 files | grep pattern2 ：显示既匹配 pattern1 又匹配 pattern2 的行

有些用于搜索的特殊符号：
\< 和 \> 分别标注单词的开始与结尾。
例如：
grep man * 会匹配 ‘Batman’、‘manic’、‘man’等
grep '\<man' * 匹配‘manic’和‘man’，但不是‘Batman’
grep '\<man\>' 只匹配‘man’，而不是‘Batman’或‘manic’等其他的字符串。
'^'：指匹配的字符串在行首
'$'：指匹配的字符串在行尾
# 传输文件
## 传输单个文件
### 上传
```shell
scp local_file remote_username@remote_ip:remote_folder  //指定远程的目录，文件名不变
scp local_file remote_username@remote_ip:remote_file  //指定文件名
scp local_file remote_ip:remote_folder
scp local_file remote_ip:remote_file
```
### 下载
```shell
scp remote_username@remote_ip:remote_file local_file
```
## 传输目录
### 上传
```shell
scp -r local_folder remote_username@remote_ip:remote_folder
scp -r local_folder remote_ip:remote_folder
```
### 下载
```shell
scp -r remote_username@remote_ip:remote_folder local_folder
```
# 容器拷贝文件
## 容器到宿主机:

docker cp mycontainer:/opt/testnew/file.txt /opt/test/
## 宿主机到容器：

docker cp /opt/test/file.txt mycontainer:/opt/testnew/