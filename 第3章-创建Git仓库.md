# 第3章 创建Git仓库

## 3.1 创建新仓库

### 3.1.1 在本地创建仓库

1、首先建立文件目录。这一步可以通过文件资源管理器完成，也可以用代码完成：

```bash
$ cd C:/Github      // 也可以在这个目录下右键菜单选择“Git Bash here”
$ mkdir Git-Test
$ cd Git-Test
$ pwd               // 查看当前路径
/Users/WWC/Git-Test
```

2、初始化本地仓库。确保当前位于仓库文件夹的目录下，在Git Bash中输入：

```bash
$ git init
Initialized empty Git repository in C:/Github/Git-Test/.git/
```

这时，在仓库文件夹中添加了一个名为“.git”的隐藏文件夹，路径后面多了一个“(master)”，表明现在位于主分支。


### 3.1.2 在远程创建仓库

在Github或Gitee网站上创建同名称的空仓库

#### 3.1.2.1 Github仓库

1、点击“ ”

2、选择。。。

3、readme。。。

（未完，有心情的话补充图片）

#### 3.1.2.2 Gitee仓库

1、点击“ ”

2、选择。。。

3、readme。。。

（未完，有心情的话补充图片）

### 3.1.3 链接到远程仓库

#### 3.1.3.1 获取并添加SSH密钥

如果出现以下提示：

```
$ git clone https:/github.com/Bitbitcode/Git-Test
Cloning into 'Git-Test'...

？填写显示的报错内容？

Please make sure you have the correct access rights
and the repository exists.
```

则需要添加SSH密钥。

1、检查是否已经存在SSH密钥：在用户目录（C:/Users/WWC）下，查看是否存在“.ssh”文件夹，如果存在，此文件夹内是否存在“id_rsa”和“id_rsa.pub”两个文件，如果已经存在，则跳过第二步。注意：“id_rsa”是私钥，必须保密，“id_rsa.pub”是公钥，无需保密；

2、创建一个SSH密钥：在Git Bash中输入以下代码，

```bash
$ ssh-keygen -t rsa -C "smilewwc@qq.com"
```

如果不需要设置密码，则全部回车即可。完成后重复第一步的检查工作；

3、在远程代码管理网站添加SSH密钥

+ Github：登陆GitHub，打开“Account settings”，“SSH Keys”页面，然后，点“Add SSH Key”，填上任意Title，在Key文本框里粘贴id_rsa.pub文件的内容；
+ Gitee：右上角用户头像 -> 菜单“修改资料”，然后选择“SSH公钥”，填写一个便于识别的标题，然后把用户主目录下的.ssh/id_rsa.pub文件的内容粘贴进去；

#### 3.1.3.2 将本地仓库链接到远程仓库

在Git Bash中输入 `git remote add origin 仓库URL.git`：

```bash
$ git remote add origin https://github.com/Bitbitcode/Git-Test.git
```

**【报错解决】**如果遇到以下提示：

```bash
fatal: refusing to merge unrelated histories
```

这是因为远程Git服务器认为这是两个根本不相干的仓库，（一个是本地库，一个是远端库），然后本地要去推送到远端，远端觉得这个本地库跟自己不相干，所以告知无法合并。解决方法：

+ 如果这不是新的仓库（即这个仓库以前创建过），那么推荐使用克隆的方法：从远端库拉下来代码，本地要加入的代码放到远端库下载到本地的库，然后提交上去，因为这样的话，你基于的库就是远端的库，这是一次update了（有关克隆仓库的详细内容将在下一节讲解）；

+ 如果这是新建的仓库，那么使用强制的方法:

  ```bash
  $ git pull origin master --allow-unrelated-histories
  ```

  后面加上 --allow-unrelated-histories ， 把两段不相干的分支进行强行合并，后面再push就可以了 git push gitlab master:init

至此我们就完成了新仓库的创建工作，之后的工作不需要再次进行上述操作，只需要普通的pull、push操作即可。

## 3.2 克隆已有仓库

在Git Bash中，先导航到克隆的位置，然后输入 `git clone 仓库的URL`：

```bash
$ cd C:/Github
$ git clone https://gitee.com/Acrylic-Studio/Git-Test
```

命令行将显示：

```bash
Cloning into 'Git-Test'...
remote: Enumerating objects: 19, done.
remote: Counting objects: 100% (19/19), done.
remote: Compressing objects: 100% (18/18), done.
remote: Total 19 (delta 7), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (19/19), 7.01 KiB | 64.00 KiB/s, done.
```

**【报错解决】**如果出现以下提示：

```bash
WWC@Surface MINGW64 /c/github
$ git push origin master
fatal: not a git repository (or any of the parent directories): .git
```

提示的意思是“这不是一个Git仓库”，注意观察此时第一行的路径并不是仓库的路径，我们之前的操作在路径“C:/Github”下，还没有进入到仓库的路径下，所以还需要导航到该仓库的目录下：

```bash
WWC@Surface MINGW64 /c/github
$ cd Git-Test

WWC@Surface MINGW64 /c/github/Git-test (master)
$
```

这时在路径后显示了“(master)”，表明目前位于主分支。

至此我们就完成了仓库的克隆工作，之后的工作不需要再次进行上述操作，只需要普通的pull、push操作即可。

## 3.3 链接多个远程仓库

最常见的操作是将一个仓库同时链接到Github和Gitee

1、在仓库目录下查看当前链接的远程仓库

```bash
$ git remote -v
```

命令行显示：

```bash
origin  https://gitee.com/Acrylic-Studio/Git-Test (fetch)
origin  https://gitee.com/Acrylic-Studio/Git-Test (push)
```

也就是说，我们平时输入的指令`$ git push origin master `中的“origin”只是一个默认名词而已，其具体地址取决于你克隆或首次链接时候的仓库URL。

2、删除已链接的远程仓库

```bash
$ git remote remove origin
```

该命令也可以简写为：`$ git remote rm origin`

3、添加新的远程仓库：`$ git remote add 远程服务器名称（可以自定义）`

```bash
$ git remote add Gitee git@gitee.com:Acrylic-Studio/Git-Test.git
$ git remote add Github git@github.com:Bitbitcode/Git-Test.git
```

这时查看远程仓库信息：

```bash
$ git remote -v
Gitee   git@gitee.com:Acrylic-Studio/Git-Test.git (fetch)
Gitee   git@gitee.com:Acrylic-Studio/Git-Test.git (push)
Github  git@github.com:Bitbitcode/Git-Test.git (fetch)
Github  git@github.com:Bitbitcode/Git-Test.git (push)
```

此后，将指令改为：`$ git push Github master `，`$ git push Gitee master `即可。