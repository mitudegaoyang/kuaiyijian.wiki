`HTML5标签audio的autoplay属性可以设置在页面打开后自动播放。这个属性本来挺好的。但是最近做了一个项目却发现在iphone上无法自动播放。`<br>
`各种查阅资料后发现原来iphone公司是考虑到用户可能是用手机流量访问的情况，为了用户流量着想，所以需要用户交互后才能播放。虽然苹果公司是出于好心，但是如果网页打开之后还需要一个交互才能听到美妙的背景音乐，那么网站的体验效果自然差了很多。可是这种问题要怎么解决呢？
冥思苦想了很久，终于做了一个艰难的决定。于是乎就这样尝试了一下：`<br>
`$(function(){`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`$("#audio")[0].play(); `<br>
`})`<br>
<br>
`<html>`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;<head>`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<script src="js/jQuery.js"></script>`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;</head>`<br>
`<body>`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;<audio id="audio" src="song.mp3" autoplay="autoplay">`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;您的浏览器不支持audio标签。`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;</audio>`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;$(function(){`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$("#audio")[0].play();`<br>
`&nbsp;&nbsp;&nbsp;&nbsp;})`<br>
`</body>`<br>
`</html>`<br>
`这里需要注意的是.play()方法是element的方法，所以需要dom节点。`<br>
`亲测iphone可用。`<br>