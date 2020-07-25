## 2.1 Git安装程序的下载

### 2.1.1 官方网站

官网慢的要死，懒得找链接了，直接去镜像下载

### 2.1.2 镜像网站

  + 华为镜像网站：[Git for Windows 下载](https://mirrors.huaweicloud.com/git-for-windows/)
  + 其他

**【注意】**

+ 由于镜像网站很多都没有 GUI 界面，所以你需要学会找哪个网址是正确的下载地址，因为有时候你打开的可能是其他文件的下载地址（比如哈希值对比文件，或者其他同名但是不是该操作系统的文件等等）。
+ Windows 系统（64位）的 Git 安装程序的文件名称为：Git-2.27.0-64-bit.exe

## 2.2 Git的安装

这里介绍一些安装步骤中的设置

## 2.3 Git的配置

Git 提供了一个叫做 git config 的工具，专门用来配置或读取相应的工作环境变量。

### 2.3.1 用户信息的配置

配置个人的用户名称和电子邮件地址：

```bash
$ git config --global user.name "BitBitcode"
$ git config --global user.email 137XXXX451@qq.com
```

参数解释:

+ user.name：用户名："BitBitcode"
+ user.email：用户邮箱：137XXXX451@qq.com
+ --global 选项：修改用户主目录下的配置文件，所有的项目会默认使用此用户配置信息。

如果需要为不同的仓库配置不同的用户信息，则需要：

```bash
$ 未完
$
```

**【注意】**

+ 如果要在某个仓库中使用其他用户名和电子邮箱地址，只要去掉 --global 选项重新配置即可，新的设定保存在当前项目的 .git/config 文件里。

### 2.3.2 文本编辑器的配置

设置Git默认使用的文本编辑器, 一般可能会是 Vi 或者 Vim。如果你有其他偏好，比如 Emacs 的话，可以重新设置：:

```bash
$ git config --global core.editor emacs
```

### 2.3.3 差异分析工具的配置

还有一个比较常用的是，在解决合并冲突时使用哪种差异分析工具。比如要改用 vimdiff 的话：

$ git config --global merge.tool vimdiff
Git 可以理解 kdiff3，tkdiff，meld，xxdiff，emerge，vimdiff，gvimdiff，ecmerge，和 opendiff 等合并工具的输出信息。

### 2.3.4 查看配置信息

1、要检查已有的配置信息，可以使用 git config --list 命令：

```bash
$ git config --list
http.postbuffer=2M
user.name=BitBitcode
user.email=137XXXX451@qq.com
```

**注意：**

+ 有时候会看到重复的变量名，那就说明它们来自不同的配置文件（比如 /etc/gitconfig 和 ~/.gitconfig），不过最终 Git 实际采用的是最后一个。

2、这些配置我们也可以在 ~/.gitconfig 或 /etc/gitconfig 看到：

```bash
vim ~/.gitconfig 
```

显示内容如下所示：

```bash
[http]
    postBuffer = 2M
[user]
    name = runoob
    email = test@runoob.com
```

3、也可以直接查阅某个环境变量的设定，只要把特定的名字跟在后面即可，像这样：

```bash
$ git config user.name
BitBitcode
```

# 