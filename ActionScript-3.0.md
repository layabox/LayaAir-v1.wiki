**Getting start with LayaAir ActionScript 3.0**

_ActionScript is an object-oriented programming language originally developed by Macromedia Inc. (since merged into Adobe Systems).
Used primarily for the development software targeting the Adobe Flash Player platform and web pages in the form of embedded SWF files._

**Software requirement:**
 * [FlashDevelop](http://www.flashdevelop.org/) or [LayaFlash IDE](http://www.layabox.com/index.php?m=content&c=index&a=lists&catid=22) : click on `立即下载` button to download
 * [LayaAir for AS3.0](http://ldc.layabox.com/index.php?m=content&c=index&a=lists&catid=28) : click on `AS版` button to download

**Installation Guide:**
  1. Integrated development environment
    * FlashDevelop :
     - Go to `Macros > Edit Macros...` in tab menu
     - Click on `Add` Button, and choose a name (cf. LayaAir_AS3)
     - Go to `Entries` and enter the folowing command: 

      ***
      `SaveAllModified`

      `RunProcessCaptured|F:\LAYABOX\dev\tools\Laya.Flash\laya.js.exe;"$(ProjectPath);iflash=false"`
      ***
     - Open a sample project from our git : `layaair/samples/as/LayaAirSamples.as3proj`
     - Run it with `Alt+F5` shortcut or go to `Macro > LayaAir_AS3`

    * LayaFlash IDE :
     - Go to `Macros > Edit Macros...` in tab menu
     - Open a sample project from our git : `layaair/samples/ts/samples/Sprite_DisplayImage.ts`

**Sample code:**