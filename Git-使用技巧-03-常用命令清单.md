# 常用 Git 命令清单
我们每天使用 Git，一般来说，日常使用只要记住下图6个命令，就可以了。<br>
但是熟练使用，恐怕要记住60～100个命令。<br>
![Git流程图](http://www.ruanyifeng.com/blogimg/asset/2015/bg2015120901.png)
下面是常用 Git 命令清单。几个专用名词的译名如下。<br>
* Workspace：工作区
* Index / Stage：暂存区
* Repository：仓库区（或本地仓库）
* Remote：远程仓库

[原文链接](http://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)

# 一、新建代码库
`# 在当前目录新建一个Git代码库`<br>
`$ git init`<br><br>
`# 新建一个目录，将其初始化为Git代码库`<br>
`$ git init [project-name]`<br><br>
`# 下载一个项目和它的整个代码历史`<br>
`$ git clone [url]`<br>

# 二、配置
Git的设置文件为`.gitconfig`，它可以在用户主目录下（全局配置），也可以在项目目录下（项目配置）。
`# 显示当前的Git配置`<br>
`$ git config --list`<br><br>
`# 编辑Git配置文件`<br>
`$ git config -e [--global]`<br><br>
`# 设置提交代码时的用户信息`<br>
`$ git config [--global] user.name "[name]"`<br>
`$ git config [--global] user.email "[email address]"`<br>