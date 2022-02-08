# Miku Miku Model
这个程序可以打开来自**初音未来：歌姬计划**（不包括PSP三部曲）的模型、贴图、动作数据和精灵（2D组件）。
除了《初音未来：歌姬计划》的游戏文件，当然你还可以打开同样使用VF5引擎制作的游戏（例：VR战士5、奇迹少女祭）。

# 环境要求
## Windows
* Windows 7/8/8.1/10/11的最新版本
* [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net472-web-installer)
* Visual C++ Redist 2015/2017/2019 [32位](https://aka.ms/vs/16/release/VC_redist.x86.exe) 和 [64位](https://aka.ms/vs/16/release/VC_redist.x64.exe)

**如果你缺少所具备项，那么程序将崩溃。**

## Linux
* 使用winetricks安装dotnet48
* 使用Wine运行程序

# 游戏数据库的配置
万物皆有开头，先别急着修改游戏文件。在开始修改之前，您必须为Miku Miku Model配置游戏数据库。
* 如果你在没有配置游戏数据库的情况下打开模型文件，那么纹理贴图的名字将不能正确显示（通常显示为Texture #xx）。
* 如果你在没有配置游戏数据库的情况下打开动作数据文件，那么关键帧集合将会直接列出，因为它们不能按骨骼分组。
  * 因此，当你缺少了游戏数据库的配置，你将不能移植动作数据。
* 但是精灵（2D组件）就不需要配置数据库。