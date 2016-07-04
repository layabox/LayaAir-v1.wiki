**Getting started with LayaAir ActionScript 3.0**

_ActionScript is an object-oriented programming language originally developed by Macromedia Inc. (since merged into Adobe Systems).
Used primarily for the development software targeting the Adobe Flash Player platform and web pages in the form of embedded SWF files._

**Software requirement:**
 * [Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48593) or [LayaAir IDE](http://ldc.layabox.com/index.php?m=content&c=index&a=lists&catid=27) : click on `下载` button to download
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
     - create sample `*.laya` project

  2. Sample code:

* Hello Laya : 
```as3
package
{
    import laya.display.Sprite;
    import laya.display.Stage;

    public class Sprite_DisplayImage
    {
        public function Sprite_DisplayImage()
        {
            Laya.init(550, 400);
            Laya.stage.scaleMode = "showall";

            var ape:Sprite = new Sprite();
            //Loading our monkey
            ape.loadImage("res/apes/monkey2.png", 220, 128);

            Laya.stage.addChild(ape);
        }
    }
}
```

 * Display 2D image : 
```as3
package
{
    import laya.display.Sprite;
    import laya.display.Stage;

    public class Sprite_DisplayImage
    {
        public function Sprite_DisplayImage()
        {
            Laya.init(550, 400);
            Laya.stage.scaleMode = "showall";

            var ape:Sprite = new Sprite();
            //Loading our monkey
            ape.loadImage("res/apes/monkey2.png", 220, 128);

            Laya.stage.addChild(ape);
        }
    }
}
```

 * 3D display : 
```as3
package
{
    import laya.display.Sprite;
    import laya.display.Stage;

    public class Sprite_DisplayImage
    {
        public function Sprite_DisplayImage()
        {
            Laya.init(550, 400);
            Laya.stage.scaleMode = "showall";

            var ape:Sprite = new Sprite();
            //Loading our monkey
            ape.loadImage("res/apes/monkey2.png", 220, 128);

            Laya.stage.addChild(ape);
        }
    }
}
```

**Further more:**
 * [Official LayaAir samples](http://layaair.ldc.layabox.com/demo/index.html#3DBase_SkinAnimation_MultiSubMeshSample)

