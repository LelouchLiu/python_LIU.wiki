## python学习遇到的问题
### 一 python对word文件进行操作
>  在学习使用python对word文件进行操作的过程中，网上推荐了python-docx包，这个包可以对word文档进行操作，在实际使用过程中发现，该包只能对.docx文件操作，而早期版本的.doc文件是使用不了的。经过查询，发现可以使用** win32com** 组件将doc文件另存为docx文件，之后再使用python-docx包操作。下面是一个示例代码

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
### 二 python对rar压缩文件操作
> 在解压文件时发现python支持解压的内置模块只有zipfile，对于rar文件需要使用第三方包进行操作，于是在网上下载了rarfile，选择它的原因就是因为他有着和zipfile类似的语法。但是单纯的rarfile只能查询包中的文件名，而解压的话会报错：`rarfile.RarCannotExec: Unrar not installed? (rarfile.UNRAR_TOOL='unrar')`这是因为缺少了unrar.exe文件。
```python
    # Set to full path of unrar.exe if it is not in PATH
    #rarfile.UNRAR_TOOL = "unrar"
    
    
        p = Popen(cmd, bufsize=0, stdout=PIPE, stdin=PIPE, stderr=STDOUT,
                  creationflags=creationflags)
```
> 上面的代码说明了要调用unrar.exe，下面的则是具体的执行命令。我们可以在文件当中设置unrar.exe的路径，也可以直接把unrar.exe放在执行目录下面。

>另外在网上看到还有使用unrar的包，好像是需要下载unrar.dll文件，因为没有具体使用，所以不甚了解。