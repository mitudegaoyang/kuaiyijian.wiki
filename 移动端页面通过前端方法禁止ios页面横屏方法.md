## 通过css媒体查询来判断，当横屏时，弹出相应提示。
`@media all and (orientation : landscape) { `<br>
`/*横屏时代码*/`<br>
`} `<br><br>
`@media all and (orientation : portrait){ `<br>
`/*竖屏时代码*/`<br>
`} `<br><br>
## 浏览器自带属性
`<!-- UC强制竖屏 -->`<br>
`<meta name="screen-orientation" content="portrait">`<br><br>
`<!-- QQ强制竖屏 -->`<br>
`<meta name="x5-orientation" content="portrait">`<br><br>
`<!-- UC强制全屏 -->`<br>
`<meta name="full-screen" content="yes">`<br><br>
`<!-- QQ强制全屏 -->`<br>
`<meta name="x5-fullscreen" content="true">`<br><br>
`<!-- UC应用模式 -->`<br>
`<meta name="browsermode" content="application">`<br><br>
`<!-- QQ应用模式 -->`<br>
`<meta name="x5-page-mode" content="app">`<br><br>
`<!-- windows phone 点击无高光 -->`<br>
`<meta name="msapplication-tap-highlight" content="no">`<br><br>
`<!-- 适应移动端 END -->`<br>