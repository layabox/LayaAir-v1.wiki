**Getting started with Laya FBX Tools**

_FBX (Filmbox) is a proprietary file format (.fbx) developed by Kaydara and owned by Autodesk since 2006. It is used to provide interoperability between digital content creation applications. The format saw wider support from other 3D software packages such as Cinema 4D, SoftImage 3D, PowerAnimator, LightWave 3D, Blender and 3D Studio MAX._

**Overview**

_Laya convert *.FBX model based on latest official SDK : [FBX SDK version 2016.1.2 release](http://help.autodesk.com/view/FBX/2016/ENU/?guid=__files_GUID_2ADB9BCE_15EA_485F_87C2_32D43F2D219D_htm)_

**System requirement:**
 * Windows 7 (32/64 bits) or newer

**Software requirement:**
 * [Microsoft DirectX 9.0C](https://www.microsoft.com/en-us/download/details.aspx?id=34429) 
 * [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) 

**Installation Guide:**
  1. Download LayaAir Tools package here : [LayaAir 3D Tools](http://ldc.layabox.com/download/tools/LayaAir3DTools1.0.zip)
  2. Extract archive file in `FBXTools` folder
    * Settings files :
     - `config.ini` : 
       - _globalPath_ defined absolute texture path to concat with current relative texture path of your FBX. Nothing means relative texture path only.
     - `LayaModelConfig.ini` : 
       - _SAVEPATH_ defined default output converting files folder, nothing means current FBX folder one. 
        - _SUBDIVISION_ make compression model depending their bones data, useful for animated model.
        - _BONESMAX_ if previous setting _SUBDIVISION_ is true, let split our mesh with this max value.
        - _STEPUNIT_ scale your model data, advice you to use one fit "meter" unit system.
        - _STATIC_ you can set it to true if you want optimize your static model in render time.
  3. Convert to Laya Model engine
    * Drag your *.FBX files into `FBXTools.exe`, you may have these following output files:
     - `.lm` : model mesh data
     - `.lmat` : material model data
     - `.ani` : skeletal animation data
     - `.lh` : hierarchy model in world position data

**Uses and Limitations:**
 * FBX Tools will not run if your folder contains not ASCII characters (cf. `D:/我的3D/...`)
 * Material model data can generate `.lmat` files. So characters such as / \ : + - are not allowed
 * [FBX SDK version 2016.1.2 release](http://help.autodesk.com/view/FBX/2016/ENU/?guid=__files_GUID_2ADB9BCE_15EA_485F_87C2_32D43F2D219D_htm) limitations.

