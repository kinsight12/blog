# 我放弃的那些软件(4)：SublimeText

我继续寻找理想的文本编辑器软件，这次介绍的是 SublimeText。

SublimeText是一款闭源商业收费的文本编辑器软件，支持Windows、Linux、MacOS三大主流操作系统。官网还提供了Windows 64位的便携版(Portable)，这一点非常好。

其实，SublimeText 的产品定位，并不是面向大众的文本编辑器软件，而是面向程序的集成开发环境(IDE),这一点尤为重要！


我下载了便携版，解压后有66MB，启动后产生本地数据，体积增加到71MB，体积还是很大的。


第一次启动SublimeText，主界面如下：

![SublimeText](./sublimetext/sbt_1.jpg)

这个界面，说实话，黑+灰的配色，实在难看！而且文件标签区域做得那么大，有必要吗？


界面语言是英文的，并没有像同类编辑器软件，能自动设置成与操作系统一致的语言。那我们来看看，能不能把界面设置为简体中文。点击菜单 `Preferences` -> `Settings` ：

![SublimeText](./sublimetext/sbt_2.jpg)

显示出设置界面，如下：

![SublimeText](./sublimetext/sbt_3.jpg)

它的设置，完全是通过手工修改配置文件来实现的。因此，我前面说过，它是面向程序员的，不是面向普通大众用户的。这个设置界面，你就能充分感受到！


在左边的窗口中，搜索一下 `lang` ，看看有没有可以直接设置的选项：

![SublimeText](./sublimetext/sbt_4.jpg)

只找到一个，`Packages/Language`，一看就不是设置主界面语言的选项。


后来，上网搜索，发现把界面切换为中文的方法是这样的:
- 调出命令面板 (Command Palette)
- 安装 Package Control 插件管理器
- 安装中文语言包 (ChineseLocalizations)
- 重启编辑器
- 切换语言为简体中文


按照上面的方法，试一下：点菜单 `Tools -> Command Palette...` :

![SublimeText](./sublimetext/sbt_5.jpg)

在提示框中，输入 `Package Control` ，选择下面的 `Install Package Control` ：

![SublimeText](./sublimetext/sbt_6.jpg)

出现 Package Control 安装成功的对话框：

![SublimeText](./sublimetext/sbt_7.jpg)

按`确定`按钮，关闭它。


再次点菜单 `Tools -> Command Palette...` (或按 Ctrl+Shift+P), 输入`install`, 选择 `Package Control: Install Package`:

![SublimeText](./sublimetext/sbt_8.jpg)

等了很久，主界面左下角一直显示 ： `Loading Packages...` :

![SublimeText](./sublimetext/sbt_9.jpg)

最后，弹出失败对话框：

![SublimeText](./sublimetext/sbt_10.jpg)

折腾半天，它还是不行啊！



那先不改界面语言了。怎么能把这个黑背景，改成草绿色，让眼睛看起来舒服一些呢？
到网上搜索，得到的答案是：通过 `Package Control` 安装主题Package, 然后自己可以在这些主题的基础上再修改。
但现在 `Package Control` 安装不了任何`Package`啊？这就无解了！！！


这东西，实在太费劲了。70多兆的软件，居然就是个空壳子，啥也没有，啥都得再额外安装Package才行。并且，安装Package的过程，也不能做到稳定可用的程度。


算了，不跟它扯犊子了，净浪费时间！！！



这是我的个人心得体会，大家在使用软件过程中遇到哪些问题，欢迎留言交流。

 
