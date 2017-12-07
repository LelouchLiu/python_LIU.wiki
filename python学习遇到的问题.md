## python学习遇到的问题
### 一 python对word文件进行操作
>  在学习使用python对word文件进行操作的过程中，网上推荐了python-docx包，这个包可以对word文档进行操作，在实际使用过程中发现，该包只能对.docx文件操作，而早期版本的.doc文件是使用不了的。经过查询，发现可以使用** win32com** 组件将doc文件另存为docx文件，之后再使用python-docx包操作。下面是一个示例代码

``` 
``` 