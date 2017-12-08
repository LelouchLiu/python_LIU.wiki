## python学习遇到的问题
### 一 python对word文件进行操作
>  在学习使用python对word文件进行操作的过程中，网上推荐了python-docx包，这个包可以对word文档进行操作，在实际使用过程中发现，该包只能对.docx文件操作，而早期版本的.doc文件是使用不了的。经过查询，发现可以使用*win32com* 组件将doc文件另存为docx文件，之后再使用python-docx包操作。下面是一个示例代码

```python
import docx
from win32com import client as wc
import sys
import os
# 首先将doc转换成docx
word = wc.Dispatch("Word.Application")

# 找到word路径 + 文件名 ，即可打开文件
#注意：路径名需要的是绝对路径，不是相对路径，因为win32com默认的
#执行路径是在c:/window/system下
full_path = os.path.join(os.getcwd(),'test.doc')
doc = word.Documents.Open(full_path)

# 使用参数16表示将doc转换成docx，保存成docx后才能 读文件
print('hello')
doc.SaveAs(os.path.join(os.getcwd(),"test2.docx"),16)
doc.Close()
word.Quit()


# 读取word内容
#　这里是以段落为单位的，下面用一个for 遍历所有段落

doc = docx.Document("test2.docx")
parag_num = 0
for para in doc.paragraphs :
    print(para.text)
``` 
***
### 二 python对rar压缩文件操作
> 在解压文件时发现python支持解压的内置模块只有zipfile，对于rar文件需要使用第三方包进行操作，于是在网上下载了rarfile，选择它的原因就是因为他有着和zipfile类似的语法。但是单纯的rarfile只能查询包中的文件名，而解压的话会报错：`rarfile.RarCannotExec: Unrar not installed? (rarfile.UNRAR_TOOL='unrar')`这是因为缺少了unrar.exe文件。
下面是作者代码中的一部分
```python
    # Set to full path of unrar.exe if it is not in PATH
    #rarfile.UNRAR_TOOL = "unrar"
    
    
        p = Popen(cmd, bufsize=0, stdout=PIPE, stdin=PIPE, stderr=STDOUT,
                  creationflags=creationflags)
```
> 上面的代码说明了要调用unrar.exe，下面的则是具体的执行命令。我们可以在文件当中设置unrar.exe的路径，也可以直接把unrar.exe放在执行目录下面。

>另外在网上看到还有使用unrar的包，好像是需要下载unrar.dll文件，因为没有具体使用，所以不甚了解。
***

### 三 cx_freeze对python打包
> 在没有安装python的电脑中，若是想使用python的程序就需要打包成exe的文件，网上有py2exe，cxfreeze等都可以，我使用的大多是cxfreeze进行打包。
>cx_freeze的打包方式有两种，一种是下载.msi文件，安装后使用命令行直接打包，另一种则是下载cx_freeze的包，在python里手动设置打包选项进行打包。


##### 1. 使用.msi文件安装
这一部分可以自行查看网上教程[cx_freeze打包文件](http://www.jianshu.com/p/23e77f752fd8)
##### 2. 使用cx_freeze包打包
可以使用`pip install cx_freeze`直接下载，也可以在[pypi](https://pypi.python.org/pypi?:action=display&name=cx_Freeze&version=5.0.2)上直接下载.whl文件安装，注意要下载和你python版本匹配的文件。[documentation](https://cx-freeze.readthedocs.io/en/latest/)

```python
import sys,os
from cx_Freeze import setup, Executable
os.environ['TCL_LIBRARY'] = r'H:\Python36-32\tcl\tcl8.6'
os.environ['TK_LIBRARY'] = r'H:\Python36-32\tcl\tk8.6'
##自己查找tk和tcl文件的位置放在里面，这个是tkinter组件所需要的
base = None
if sys.platform == 'win32':
    base = 'Win32GUI'
#include_files = [r"H:\Python36-32\DLLs\tcl86t.dll",r"H:\Python36-32\DLLs\tk86t.dll"]
#packages=[r'G:\github\python-\tkinterS\manage',r"G:\github\python-\cfn\fileDeal"]

executables = [
    Executable('tkinterS/ui.py', base=base)
]

setup(name='simple_Tkinter',
      version='0.1',
      description='Sample cx_Freeze Tkinter script',
      options={"build_exe": {'path': sys.path + ['tkinterS']+['cfn']}},
#path：sys.path是系统path,你需要将你不在运行目录下的.py文件所在的文件夹里加到
#path中，可以使用相对路径

#额外还有一些其他属性，如include_files,如果你需要加入图片、可执行文件，就把他加进去
      executables=executables
      )
```
之后运行`python setup.py build`就回在目录下生成一个build文件夹，里面有你需要的.exe文件。

如果还是找不到合适setup.py的话，可以查看[作者范例](https://github.com/anthony-tuininga/cx_Freeze/tree/master/cx_Freeze/samples)，从中找到或者组合出合适自己代码的setup.py文件。