**Current version : 0.48**

**Getting started with Laya Unity plugin for Laya model Converter**

_Unity is a cross-platform game engine developed by Unity Technologies and used to develop video games for PC, consoles, mobile devices and websites._

**Overview**

_Laya Unity plugin is an extension for Unity3d which allows you to export gameobject for LayaAir engine._
_You are free to design and edit LayaItem.cs file, and set export parameters._

**System requirement:**
 * Windows 7 (64 bits) or newer

**Software requirement:**
 * [Unity v5.5.0f3 or higher](http://unity3d.com/get-unity/download) (64 bits)
 * [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) 

**Installation Guide:**
  1. Download LayaAir Tools package here : [LayaUnity Plugin](http://ldc.layabox.com/download/tools/LayaAir3DConvertTools.zip)
  2. Put your unitypackage from `U3DTools` folder into your main unity project. Launch your project then double click our unitypackage for extraction.
    * Settings files :
     - `LayaItem.cs` : 
       - _SAVEPATH_ defined default output folder, nothing means current FBX folder one. 
        - _BONESMAX_ if previous setting _SUBDIVISION_ is true, let split our mesh with this max value.
        - _STEPUNIT_ scale your model data, advice you to use one fit "meter" unit system.
  3. Convert to Laya Model engine
    * In menu, select `LayaTools > Export Scene (输出场景)`, then in the new windows, choose the folder to export your scene.
     - [YOU MUST SELECT PARENT GAMEOBJECT IF YOU CHECK: `Selected elements only`]

**Link & resources:**
 * [unity scene archive](#) : contains unity scene and laya model files

