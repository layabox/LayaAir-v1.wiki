**Getting started with Laya FBX Tools for Model Converter**

_FBX (Filmbox) is a proprietary file format (.fbx) developed by Kaydara and owned by Autodesk since 2006. It is used to provide interoperability between digital content creation applications. The format saw wider support from other 3D software packages such as Cinema 4D, SoftImage 3D, PowerAnimator, LightWave 3D and 3D Studio MAX._

**Software requirement:**
 * Windows 7 (32/64 bits) or newer

**Software requirement:**
 * [Microsoft DirectX 9.0C](https://www.microsoft.com/en-us/download/details.aspx?id=34429) 
 * [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) 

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

