**Getting started with LayaAir TypeScript**

_TypeScript is a free and open source programming language developed and maintained by Microsoft.
Designed for development of large applications and transcompiles to JavaScript. More info at: [typescriptlang](http://www.typescriptlang.org/)_

**Software requirement:**
 * [Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48593) or [LayaFlash IDE](http://www.layabox.com/index.php?m=content&c=index&a=lists&catid=22) : click on `立即下载` button to download
 * [LayaAir for TS](http://ldc.layabox.com/index.php?m=content&c=index&a=lists&catid=28) : click on `TS版` button to download

**Installation Guide:**
  1. Integrated development environment
    * Visual Studio 2015 :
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
     - create sample `*.laya` project

  2. Sample code:

* Hello Laya : 
```ts
/// <reference path="../../libs/LayaAir.d.ts" />
class Sprite_DisplayImage{

    constructor(){
        Laya.init(550, 400);
        Laya.stage.scaleMode = "showall";

        var ape = new Laya.Sprite();
        //Loading our monkey
        ape.loadImage("res/apes/monkey2.png", 220, 128);

        Laya.stage.addChild(ape);
    }
}
new Sprite_DisplayImage();
```

 * Display 2D image : 
```ts
/// <reference path="../../libs/LayaAir.d.ts" />
class Sprite_DisplayImage{

    constructor(){
        Laya.init(550, 400);
        Laya.stage.scaleMode = "showall";

        var ape = new Laya.Sprite();
        //Loading our monkey
        ape.loadImage("res/apes/monkey2.png", 220, 128);

        Laya.stage.addChild(ape);
    }
}
new Sprite_DisplayImage();
```

 * 3D display : 
```ts
/// <reference path="../../libs/LayaAir.d.ts" />
class Sprite_DisplayImage{

    constructor(){
        Laya.init(550, 400);
        Laya.stage.scaleMode = "showall";

        var ape = new Laya.Sprite();
        //Loading our monkey
        ape.loadImage("res/apes/monkey2.png", 220, 128);

        Laya.stage.addChild(ape);
    }
}
new Sprite_DisplayImage();
```

**Further more:**
 * [Official LayaAir samples](http://layaair.ldc.layabox.com/demo/index.html#3DBase_SkinAnimation_MultiSubMeshSample)

