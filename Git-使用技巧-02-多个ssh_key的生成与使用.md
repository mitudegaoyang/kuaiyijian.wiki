## 生成多个ssh_key的方法
### 首先输入用户名以及邮箱地址
`git config --global user.name "Your Name"`<br>
`git config --global user.email "Your Email Address"`<br>
### 生成第一个ssh
`ssh-keygen -t rsa -C "Your Email Address"`<br>
Ps.`ssh-keygen -t rsa -C "13683265113@163.com"`<br>
### 生成第二个ssh
#### 方法一:需要在指令后加 -f 'Your Name' 加以区分
`ssh-keygen -t rsa -C “Your Email Address” -f 'Your Name'`<br>
Ps.`ssh-keygen -t rsa -C “gaotianyang@haomo-studio.com” -f 'gaotianyangHM'`<br>
`(此时会在.ssh下生成gaotianyangHM & gaotianyangHM.pub)`
#### 方法二:需要在指令执行后 在存储时起名字
`ssh-keygen -t rsa -C "Your Email Address"`<br>
`Enter file in which to save the key (/c/Users/Lenovo/.ssh/id_rsa):'Your Name'`<br>
Ps.`Enter file in which to save the key (/c/Users/Lenovo/.ssh/id_rsa):'gaotianyangHM'`<br>
`(此时同样会在.ssh下生成gaotianyangHM & gaotianyangHM.pub)`
![ssh生成图例](http://img.blog.csdn.net/20150112153757353?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvaXRteWhvbWUxOTkw/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
## 多个ssh_key的使用
### 在.ssh/下创建config文件 内容如下
`Host github.com`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`HostName github.com`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`PreferredAuthentications publickey`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`IdentityFile ~/.ssh/id_rsa`<br><br>
`Host my.github.com`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`HostName github.com`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`PreferredAuthentications publickey`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`IdentityFile ~/.ssh/my`<br><br>
Ps.`Host名字随意，接下来会用到`
### 测试配置是否正确
`ssh -T git@github.com`
![测试图例1](http://img.blog.csdn.net/20150112154208092)<br>
`ssh -T git@gaotianyangHM.github.com`
![测试图例2](http://img.blog.csdn.net/20150112154217062)<br>
Ps.`如果出现Hi xxx!You've successfully authenticated 就说明连接成功了`
### 现在就以下种情况给出不同的做法：
#### 1、本地已经创建或已经clone到本地：
##### 如下两种解决方法：
打开.Git/config文件<br>
`#更改[remote "origin"]项中的url中的`<br>
`#my.github.com 对应上面配置的host`<br>
`[remote "origin"]`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`url = git@my.github.com:itmyline/blog.git`<br>
或者在Git Bash中提交的时候修改remote<br>
`$ git remote rm origin`<br>
`$ git remote add origin git@my.github.com:itmyline/blog.git`<br>
#### 2、clone仓库时对应配置host对应的账户
`#my.github.com对应一个账号`<br>
`git clone git@my.github.com:username/repo.git`<br>
Ps.`git clone git@HM.github.com:username/repo.git`<br>
Ps.`git clone git@gtyHM.github.com:username/repo.git`<br>
### 借鉴文章链接
#### [生成多个key](http://blog.csdn.net/u012365926/article/details/52293036)
#### [多个key之间切换](http://blog.csdn.net/itmyhome1990/article/details/42643233)