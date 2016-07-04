**Getting started with Laya Unity plugin for Laya model Converter**

_Unity is a cross-platform game engine developed by Unity Technologies and used to develop video games for PC, consoles, mobile devices and websites_

**System requirement:**
 * Windows 7 (32/64 bits) or newer

**Software requirement:**
 * [Unity v5.3.3f1 or higher](http://unity3d.com/get-unity/download) 
 * [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) 

**Overview**

_`Laya Unity plugin` is an extension for Unity3d which allows you to export gameobject for LayaAir engine._
_You are free to design and edit LayaItem.cs file, and set parameters exporter._

**Installation Guide:**
  1. Download LayaAir Tools package here : [LayaAirTools]()
  2. Extract unitypackage
    * Settings files :
     - `config.ini` : legacy version, unused now.
     - `LayaModelConfig.ini` : 
       - _SAVEPATH_ defined default output folder, nothing means current FBX folder one. 
        - _SUBDIVISION_ make compression model depending their bones data, useful for animated model.
        - _BONESMAX_ if previous setting _SUBDIVISION_ is true, let split our mesh with this max value.
        - _STEPUNIT_ scale your model data, advice you to use one fit "meter" unit system.
        - STATIC you can set it to true if you want optimize your static model in render time.
  3. Convert to Laya Model engine
    * Drag your *.FBX files into `FBXTools.exe`, you may have these following output files:
     - `.lm` : model mesh data
     - `.lmat` : material model data
     - `.ani` : skeletal animation data
     - `.lh` : hierarchy model in world position data

**Further more:**
 * [Official LayaAir samples](http://layaair.ldc.layabox.com/demo/index.html#3DBase_SkinAnimation_MultiSubMeshSample)

