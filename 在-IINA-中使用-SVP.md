## 适用于1.0.6以及之后版本

**为了最大程度地减少安装问题，请考虑至少使用macOS 10.14.6！如有所需，请参阅下面有关10.13和更早版本的说明。**

最好直接按照SVP团队提供的[英文教程](https://www.svp-team.com/wiki/SVP:IINA)

或者按照本WIKI的[英文版本](https://github.com/iina/iina/wiki/Use-SVP-with-IINA)安装配置svp。

如有不解，请尝试按照SVP团队提供的[英文详细指南](https://www.svp-team.com/wiki/SVP:Mac#Manual_installation)安装mpv。

### 以下为安装mpv指南的简要指导：

_注意_：想要使用svp，注意是使用您自己的mpv版本而不是IINA附带的版本。

* 安装SVP 4 Mac DMG映像

    将“ SVP 4 Mac”图标移到“应用程序”中


* 安装自己的mpv

    按住Ctrl键双击Install mpv.command脚本以安装下面列出的所有内容，并编辑默认的mpv.conf。

    _注意_：您不需要在每次SVP的更新上都运行此命令。

* 从IINA 1.0.6开始，您应该替换或链接有关于mpv的dylib文件，而不是而不是仅仅删除它们，因为IINA不会从系统默认路径中搜索dylib。请参考下面简明教程步骤5及以后

### 如果需要更新SVP应用：

下载[更新的DMG包](https://www.svp-team.com/get/)
挂载它并在应用程序中替换SVP 4 Mac.app 就好！

更新SVP时无需运行Install mpv.command！

将mpv更新到较新版本：打开Terminal并输入

`brew upgrade mpv
`

之后请参考下面简明教程步骤6及以后

### 如果需要卸载SVP应用：

要删除SVP，只需从“应用程序”中删除SVP 4 Mac.app。

此外，如果要删除所有的Homebrew软件包（包括mpv视频播放器），请从终端运行以下命令：

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall.sh)"`

_请注意_，它将从Homebrew中删除所有内容，而不仅仅是mpv依赖项。



## == 简明教程（面向有一定基础的用户） ==

1. 安装命令行开发者工具。
2. 安装 Homebrew。
3. 使用 Homebrew 安装 luajit。
4. 使用 Homebrew 安装 mpv（0.30 以上）
5. （SVP 开发者推荐配置）在 SVP 设置中，将 <code>main->setup->mpv</code> 的值改为 <code>/tmp/mpvsocket;/tmp/iinasocket</code>。
6. 在 IINA 中添加 MPV 选项：<code>input-ipc-server=/tmp/iinasocket</code>。

    **请注意，每次IINA更新之后，以下步骤都是必不可少的！**

    安装IINA，假设您已经在/Applications/IINA.app中安装过它

    **第一次启动它，然后退出。这很重要**

7. 打开终端输入以下命令来删除IINA自带的所有关于mpv的libmpv.*文件：

    `rm -f /Applications/IINA.app/Contents/Frameworks/libmpv.*
`

8. 继续在终端输入以下命令，将Homebrew的mpv链接到IINA.app：

    `ln -s /usr/local/lib/libmpv.1.dylib /Applications/IINA.app/Contents/Frameworks/libmpv.1.dylib
`
其余步骤仅是首次安装。

再次运行IINA，打开“偏好设置”，转到“高级”部分。选中“启用高级设置”选项，然后在“其他mpv选项”字段中添加一些选项：

Name —— Value

input-ipc-server —— /tmp/iinasocket

hr-seek-framedrop —— no


***

如果您使用的是较旧的macOS版本（例如10.13），请使用--disable-swift选项编译mpv。

由于Homebrew删除了这些标志，因此您必须运行

    `brew edit mpv`

并手动更改公式，如下所示：

![image](https://user-images.githubusercontent.com/8478049/79249014-3910cb80-7eaf-11ea-9310-1fde57c578ad.png)



# **遗留教程未更新仅供参考**

== 详细教程 ==
首先安装命令行开发者工具，在终端（Terminal.app）中执行命令

<pre>xcode-select --install</pre>

之后在弹出的窗口中点击“Install”。

[[https://user-images.githubusercontent.com/861659/28937039-864eb400-78c4-11e7-84b7-f90bdbed77e7.png]]

安装完成后，在终端中执行以下命令以安装 Homebrew。

<pre>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</pre>

安装过程中，需要输入当前用户的密码以完成权限设置等安装步骤。注意在输入密码时，终端中并不会回显星号，只要继续输入密码并回车即可。

完成之后，首先执行以下命令安装 luajit：

<pre>brew install luajit</pre>

之后执行以下命令编译并安装 mpv：

<pre>brew install mpv</pre> 现在已经自带支持Vapoursynth，但不要通过<code>brew cask install mpv</code>进行安装

Homebrew 会自动下载所有需要的软件完成编译和安装，请耐心等待完成。如果速度过慢，请考虑科学上网等方式。<br>
出现类似 <code>🍺  /usr/local/Cellar/mpv/0.26.0: 27 files, 6.6MB, built in 4 minutes 54 seconds</code> 即代表安装成功完成。
<i>注：</i>请确认上述提示中的版本号大于等于 0.29.0，否则无法兼容新版 IINA。

执行以下命令找到mpv中的dylib文件：
<pre>brew ls mpv</pre>
找到其中类似<code>/usr/local/Cellar/mpv/0.31.0/lib/libmpv.1.107.0.dylib </code>的上级文件夹，执行以下命令将文件夹打开
<pre>open /usr/local/Cellar/mpv/0.31.0/lib</pre>
找到<code>libmpv*.dylib</code> （包括libmpv*.dylib等文件的替身文件)的几个文件。
将其拷贝到 <code>IINA.app/Frameworks</code> 下，已有的<code>libmpv.1.dylib</code>需要被mpv中的替换掉。

如何打开<code>IINA.app/Frameworks</code>：

在 Finder 中右键点击 IINA，选择“显示包内容”：

[[https://user-images.githubusercontent.com/861659/28940885-1f746998-78d1-11e7-8e1d-513f77148fa6.png]]

之后打开 <code>Contents/Frameworks/</code> 。

我们需要添加额外 MPV 选项才能在 IINA 中使用 SVP。添加额外 MPV 选项的设置位于 IINA 偏好设置的“高级”标签中。<br>
添加名为 <code>input-ipc-server</code> 的选项，并设置其值为 <code>/tmp/mpvsocket</code>。

[[https://user-images.githubusercontent.com/861659/28940967-661943d2-78d1-11e7-86f2-b9b54224e018.png]]

之后重新启动 IINA 以使配置生效。

如果一切正常，再次播放视频时将会出现 SVP 的 OSD，代表 SVP 已经在正常工作。也可以在 SVP 控制面板的性能监视器中查看 SVP 的工作状态。在播放视频时，效果应该类似这样：

[[https://user-images.githubusercontent.com/861659/28940903-32112172-78d1-11e7-9524-2d0c772ddaa2.png]]

注：SVP 开发者推荐对 SVP 设置进行修改，但是不修改也可以正常使用。

注：安装 luajit 是为了避免无法启用 youtube-dl 支持而导致 IINA 调用相关参数时报错。