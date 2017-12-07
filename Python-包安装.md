#### 前言
>学习python的时候总是会下载各种各样的包，有的exe格式，有的是whl格式，还有的是源码格式。虽然pip很好用，但是有时候pip是下载不到所需要的包的，只能手动安装。下面介绍一下自己常用的几种方法。

### 二 .whl文件安装
这个是比较常用的一种安装方式，在pypi网站上大多是whl文件的包，安装起来也比较简单 输入`pip install ***.whl` 就可以了，但要注意的是，你所下载的包必须和你的python版本对应，不然安装会报错。另外在网上下的zip格式的包也可以通过`pip install ***.zip` 还会自动安装你的包的依赖，如果本地没有会自动从网上下载，具体看三。
### 三 pip install
这是最常用的方法，输入`pip install flask`flask是包名称，就会在默认网上自动搜索适合你python 版本的包，之后下载安装，需要注意的是，有的时候网络不好会发生超时错误，还有网站上的包可能不是最新的，假如你在使用刚刚发布的python版本，可能下载不到适合你的包。
### 常用命令
1. `pip freeze > requirement.txt`
重定向使用的库，就是把已安装的库的名称输入到 requirement.txt文件当中，
2. `pip install -r requirement.txt` 按照txt文件中的名字把包依次下载安装
3. `pip wheel -r requirement.txt`按照txt文件中的名字，把包依次下载，这样你可以把包拷贝至没有上网的电脑中安装，接下来就要使用`pip install --use-wheel --no-index --find-links=wheelhouse -r requirements.txt` 这个命令就是离线安装包的命令