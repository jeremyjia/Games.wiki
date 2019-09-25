利用ngrok技术将个人电脑搭建成对外的服务器

一引言

通常来说，我们想要在互联网上发布自己开发的应用程序，需要租用一个服务器来上传程序打包的静态资源文件，还要购买一个域名。
然后就可以把程序的URL地址公给布大家访问了。如果是公司级别的项目这样做还好，但如果仅仅是个人的项目的话，服务器和域名是一笔不小的开销。
这篇文章就是给大家提供一个免费的解决方案而无需租用额外的服务器和购买域名。

二详细步骤

1. 首先你需要准备一台可以上网的电脑，本例以Windows 7为例，访问网址https://ngrok.com/download并下载"ngrok.exe"程序。
2. 在CMD命令窗口运行命令"ngrok.exe http 8080",8080是端口号，可根据情况修改。得到图1所示的结果
![1](https://jeremyjia.github.io/Games/issues/9/1.png)
    如图1所示，http://a1c2c29f.ngrok.io -> http://localhost:8080，这句话的意思是生成了一个动态的域名“http://a1c2c29f.ngrok.io”并绑定到你本机的8080端口。
	
3. 接下来的任务是在8080端口启动一个应用程序，程序可以是ASP，PHP，Java Application等等任意的服务端应用。这里以Node.js举例，不熟悉Node.js的同学可百度一下它。
   编写一个简单的服务端启动脚本server.js.
		var http=require('http');
		var server=http.createServer(function(req,res){
		  res.write('Hello,Welcome to Jeremy's site!');
		  res.end();
		});
		server.listen(8080)
4. 运行命令"node server.js"启动这个脚本. 如图2所示 
5. 在另外一台电脑上访问刚才的那个域名https://a1c2c29f.ngrok.io，就可以在浏览器里看到下面这几话了
   Hello,Welcome to Jeremy's site!
   这说明成功的访问到了刚才的那台电脑上部署的Node.js应用程序
   
三总结
  ngrok.exe是一个强大的内网穿透工具可以将内网IP映射成对外可访问的域名，我们利用这个技术就可以把个人电脑搭建成一个对外的服务器来让外部网络访问我们的应用程序
  这对于开发调试我们的程序还是很有帮助的。