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

游戏数据库的配置都需要四个文件：

* Objset Database（模型数据库）
  * 模型数据库包含游戏中每个模型与子模型的相关信息。
  * 需要保存前更正子模型的ID。
  * 文件名为**obj_db.bin**。如果是存在于追加数据，那么它的文件名将是***mdata_obj_db.bin**。
  * 文件存在于**rom\objset**。
* Texture Database（贴图数据库）
  * 贴图数据库包含游戏中每一贴图的名称与ID。
  * 当你保存新的模型时，如果数据库中没有同名贴图，它会自动添加ID并保存到贴图数据库中。
  * 文件名为**tex_db.bin**。如果是存在于追加数据，那么它的文件名将是***mdata_tex_db.bin**。
  * 文件存在于**rom\objset**。
* Bone Database（骨骼数据库）
  * 骨骼数据库包含游戏中每一个角色的骨骼结构信息。
  * 在保存模型时更正模型的骨骼ID。
  * 移植与被移植的动作数据都必须拥有骨骼数据库。
  * 文件名为**tex_db.bin**或以**.bon**为后缀。
  * 文件存在于**rom\**。
* Motion Database（动作数据库）
* 动作数据库包含游戏中每一个动作数据的信息。
* 移植与被移植的动作数据都必须拥有动作数据库。
* 文件存在**mot_db.farc**。如果是存在于追加数据，那么它的文件名将是***mdata_mot_db.farc**。（需解包.farc，导入其中的bin文件）
* 文件存在于**rom\rob**。