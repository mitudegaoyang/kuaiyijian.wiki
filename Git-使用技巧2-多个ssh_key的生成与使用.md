### 首先更改用户名以及邮箱地址
`git config --global user.name "用户名"`<br>
`git config --global user.email "注册邮箱"`<br>
### 如果只有一个ssh
`ssh-keygen -t rsa -C "Your Email Address"`<br>
ps.`ssh-keygen -t rsa -C "13683265113@163.com"`<br>
### 如果有多个ssh需要加 -f 'Your Name' 加以区分
`ssh-keygen -t rsa -C “Your Email Address” -f 'Your Name'`<br>
ps.`ssh-keygen -t rsa -C “gaotianyang@haomo-studio.com” -f 'gaotianyanghaomokeji'`<br>
### 借鉴文章
#### [生成多个key](http://blog.csdn.net/u012365926/article/details/52293036)
#### [多个key之间切换](http://blog.csdn.net/itmyhome1990/article/details/42643233)