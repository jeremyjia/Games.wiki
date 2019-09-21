### Members: 
  littleflute, jeremyjia, xiyu

### Task finished:
  * Research and confirm if Github provide a way to write a comment. (Jeremyjia)
  * We can use "Release" page to save big sized files. (Littleflute)
  * Write a chat demo to verify the feasibility of P2P chess.(Jeremyjia)
  * 用微信公众号发布一篇文章，敦煌游记1(xiyu)
       *  公众号类似一家报社，我们用它来推广我们的东西，技术，英语，游记...
       *  公众号白名单. (Xiyu)
       *  WeixinJSBridge 关注指定的公众号.(研究失败，可能是腾讯已经废弃相关的API)
  * 微信公众号历史性收益. (Littleflute)
       *  腾讯策略调整,广告功能被开通(500人关注)
  * android Chat. (Jeremyjia)
       * Based on github API and libgdx'Net interface to implement.
       * P2P chat the similar options as implemented in JS.
       * Support only limited Chinese character input.(Hiero.jar tool)
  * P2P five (Jeremyjia, 五子棋在线)
       * Json format to save data. #36
       * Turn.
       * Current pos.
       * 增加登录用户名显示，名字是随机的
       * 记录哪个用户下的棋子
  * JS Chat 程序增加Command功能.(Jeremyjia)
       * 关于聊天程序与下棋程序的集成(虚拟现实)
       * 通过CMD:number调出目前的JS程序，类似一个插件调用的接口
  * 不同的App程序可以同时安装到手机(Xiyu)
       * 通过application id解决
  * 利用ngrok技术将个人电脑搭建成对外的服务器(Jeremyjia)
       * 初步验证成功技术可行性

###  Task inprogress:
   * Write a MediaPlayer sample. (Littleflute)
      * Lyrics Editor
   * CChess P2P.(Littleflute)
      * 遇到一个只显示一个车的问题
   * 五子棋P2P. (Jeremyjia)
       * 胜负判断
       * 与Chat集成
   * Chat 程序增加数据加密功能.(Xiyu)
       * Comment Id
       * Read, Write
   * JS Chat 用户管理功能设计.(Jeremyjia, Littleflute)

### Task to do:
  * Feature request for SearchPathDemo of JavaScript version. (Jeremyjia Xiyu)
     * Exposure UI to allow user chooes different algorithms. Suggest use menu items. (Jeremyjia)
     * Implement save and loade map function. (Jeremyjia)
  * Familar with git command line usgae. (Jeremyjia, Xiyu)
  *  Bugs fix for 3x3 Game. (Jeremyjia)
     * If the init array is [8,7,6, 5,4,3, 2,1,9] the AI search will be no response.（OOM）
     * Implement of importing a map from a comment. (Jeremyjia)
  * Implement SearchPathDemo Android version. (Jeremyjia)
      * Have done the mouse event and drawing board. 
  * Active "https://littleflute.oschina.io/beautifullover". (TBD)
  * 研究如何在线播放一个音视频文件（流媒体技术），不是下载文件播放. (Xiyu)
  * Android版本的程序实现类似插件功能.(TBD)
      * 插件应该是运行时的概念，可以随时装卸，此处的需求应该是一个高效的管理配置我们的demo程序问题.
      * 关于Android APP的插件设计.(TBD)
  * 聊天室程序.(Jeremyjia, Xiyu)
  * 研究GitHub的webhooks功能. (TBD)
  * 用Java解析SVG文件，实现绘图.(TBD)
  * 重温MVC设计模式，灵活运用到现有的设计中. (All)
  * 学习JavaScript的闭包用法.(Jeremyjia)
  * 研究JIN技术在手机上的实现. (Jeremyjia)
     *  Java与C,C++,JS等语言的调用问题
  * c5.js alert("The http status code:"+xmlHttpReg.status); 换一种形式提示
      * 原因确认. 多个Comments，多个Token
      * 换一种形式提示，如直接在页面上有个状态栏
 
总体目标：我们所写的这些程序，不仅仅只是以单纯的学习娱乐为目的，最终目标是能够给他人和社会带来价值.

感受：程序应具备虚拟现实的功能，应运用设计模式的思想，应具备人工智能的因素，加强互动和交流，一个APP多种功能
      做东西尽量做到精致，细心打磨
### 近期目标:
   1. 定版发行一个播放器软件.
   2. 发布推箱子或者Gline Game.(TBD)
   3. 中国象棋双人对弈.(可行性验证已完成)
   4. 五子棋双人对弈. (基本功能已实现)
   5. 聊天室(基于GitHub API实现)，支持多种客户端，如MFC，Android，JavaScript...
   
