# 寻找完美的截图软件(3) - PixPin与Lightshot

继续寻找我心目中理想的截图软件，这次尝试的是 PixPin与Lightshot两款软件。


PixPin 是商业闭源软件，有免费版和Pro收费版，支持Windows和macOS，并且Windows平台还提供了便携版。
我下载便携版，PixPin_win_3.7.4.8.zip，这个zip文件的体积就高达80M，解压后160M。
体积实在太大了，不符合我对精品软件体积的要求，因此直接放弃。


再看看 Lightshot。
Lightshot 是完全免费的屏幕截图软件，支持Windows和Mac，官网 app.prntscr.com 提供的都是安装包。
最新版本 5.5.0.7. 安装包文件名为 `setup-lightshot.exe`,大小 2.7MB，非常小巧。


运行 `setup-lightshot.exe`，安装界面如下：

![Lightshot](./lightshot/lightshot_1.jpg)

安装语言会根据操作系统自动选择，支持的语言非常多，有几十种。保持默认，点"确定"按钮，进入下一个界面：

![Lightshot](./lightshot/lightshot_2.jpg)

选择 "我接受协议"，点 "下一步" 按钮，就直接开始安装了，最后显示安装完成界面：

![Lightshot](./lightshot/lightshot_3.jpg)

没有可以让你选择安装位置的界面。这一点，倒是非常出乎我的意料。


安装后，Lightshot就直接运行起来了，在任务栏托盘区出现一个图标：

![Lightshot](./lightshot/lightshot_4.jpg)

在托盘图标上点右键，弹出主菜单：

![Lightshot](./lightshot/lightshot_5.jpg)

点"截屏"菜单，屏幕上会出现一层遮罩，但鼠标下的窗口或者控件，不会被高亮识别：

![Lightshot](./lightshot/lightshot_6.jpg)

也就是说，**它只支持唯一一种截图：用鼠标拖拽一个矩形区域来截图**。


用鼠标拖拽一个矩形区域，然后Lightshot自动显示出工具条：

![Lightshot](./lightshot/lightshot_7.jpg)

水平的工具条图标，依次是：上传图片到prntscr.com、分享、在Google中搜索类似图片、打印、复制、存盘、关闭。
垂直的工具条图标，依次是：铅笔、直线、箭头、矩形、标记、文本、颜色、撤销。

工具条提供的功能项，还是非常少的。


这种截图后，保持在屏幕遮蔽模式，在原地显示工具条进行图片处理的方式，我在评测Snipaste的文章中讲过它的弊端。这里不在赘述，想了解的请看我前面写的Snipaste的文章。


另外，我找到了Lightshot的安装位置，是在 `C:\Program Files (x86)\Skillbrains\lightshot` 目录下:

![Lightshot](./lightshot/lightshot_8.jpg)

安装后只有4M，还是比较小的。
但为什么显示有63个文件呢？ 我点开 子目录 `5.5.0.7` :

![Lightshot](./lightshot/lightshot_9.jpg)

怎么又出现一个 lightshot.exe ???  令人费解！


更奇怪的是，这两个 lightshot.exe 分别运行起来后，在关于对话框中显示的版本号，都是 `5.5.0.4`,而不是 `5.5.0.7` :

![Lightshot](./lightshot/lightshot_10.jpg)

这版本管理的，我彻底无语了！



结论：
1）PixPin 体积太大，直接放弃。
2）Lightshot体积小巧，但功能太少，只支持矩形区域截屏，后续处理功能薄弱，版本管理混乱，也放弃。


