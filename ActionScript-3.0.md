**Getting started with LayaAir ActionScript 3.0**

_ActionScript is an object-oriented programming language originally developed by Macromedia Inc. (since merged into Adobe Systems).
Used primarily for the development software targeting the Adobe Flash Player platform and web pages in the form of embedded SWF files._

**Software requirement:**
 * [FlashDevelop](www.flashdevelop.org) or [LayaAir IDE](http://ldc.layabox.com/index.php?m=content&c=index&a=lists&catid=27) : click on `下载` button to download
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
     - Create a new 'AS3 Project'
     - Go to `Project > Properties...` ,then a new window should appear. Click on `Classpaths` tab , and select your LayaAir AS3 folder (F:\LayaAirAs3_1.0.0\as\libs\src).
     - Run it with `Alt+F5` shortcut or go to `Macro > LayaAir_AS3`

    * LayaAir IDE :
     - [LayaAir IDE with AS3.0](http://ldc.layabox.com/index.php?m=content&c=index&a=show&catid=29&id=159)

  2. Run sample code:

* Hello Laya : 
```as3
package
{
	import laya.display.Stage;
	import laya.display.Text;
	import laya.utils.Browser;
	import laya.webgl.WebGL;
	
	public class Text_ComplexStyle
	{
		public function Text_ComplexStyle()
		{
			Laya.init(Browser.clientWidth, Browser.clientHeight, WebGL);

			Laya.stage.alignV = Stage.ALIGN_MIDDLE;
			Laya.stage.alignH = Stage.ALIGN_CENTER;

			Laya.stage.scaleMode = "showall";
			Laya.stage.bgColor = "#232628";

			var txt:Text = new Text();
			txt.text = "Hello Laya !";
			txt.width = 400;
			txt.wordWrap = true;
			
			txt.align = "center";
			txt.fontSize = 40;
			txt.font = "Microsoft YaHei";
			txt.color = "#25B6A0";
			txt.bold = true;
			txt.leading = 5;
			
			txt.stroke = 4;
			txt.strokeColor = "#ffffff";
			
			txt.borderColor = "#00ff00"
			
			txt.x = (Laya.stage.width - txt.textWidth) / 2;
			txt.y = (Laya.stage.height - txt.textHeight) / 2;
			
			Laya.stage.addChild(txt);
		}
	}
	
}
```

 * Display 2D image : 
  - Add your asset ressource `layabox.png` in `bin/h5/` folder,
you can get some from [layaair-examples](https://github.com/layabox/layaair-examples)
  - then write the following code : 
```as3
package
{
    import laya.display.Sprite;
    import laya.display.Stage;

    public class Sprite_DisplayImage
    {
        public function Sprite_DisplayImage()
        {
            Laya.init(480, 320);
            Laya.stage.scaleMode = "showall";

            var ape:Sprite = new Sprite();
            //Loading our monkey
            ape.loadImage("layabox.png", 0, 0 , 240, 160);

            Laya.stage.addChild(ape);
        }
    }
}
```

 * 3D display : 
  - Add your asset ressource `dude-him.lm`, `dude.ani` in `bin/h5/` folder,
you can get some from [layaair-examples](https://github.com/layabox/layaair-examples)
  - then write the following code : 
```as3
package threeDimen.primaryStage {
	import laya.d3.Laya3D;
	import laya.d3.component.Component3D;
	import laya.d3.component.animation.SkinAnimations;
	import laya.d3.core.camera.Camera;
	import laya.d3.core.fileModel.Mesh;
	import laya.d3.core.light.DirectionLight;
	import laya.d3.core.scene.BaseScene;
	import laya.d3.core.scene.Scene;
	import laya.d3.math.Vector3;
	import laya.d3.math.Viewport;
	import laya.display.Stage;
	import laya.events.Event;
	import laya.utils.Stat;
	
	public class SkinAnimation_MultiSubMeshSample {
		private var skinMesh:Mesh;
		private var skinAni:SkinAnimations;
		
		public function SkinAnimation_MultiSubMeshSample() {
			Laya3D.init(0, 0);
			Laya.stage.scaleMode = Stage.SCALE_FULL;
			Laya.stage.screenMode = Stage.SCREEN_NONE;
			Stat.show();
			
			var scene:Scene = Laya.stage.addChild(new Scene()) as Scene;
			
			scene.currentCamera = (scene.addChild(new Camera(new Viewport(0, 0, Laya.stage.width, Laya.stage.height), Math.PI / 3, 0, 0.1, 100))) as Camera;
			scene.currentCamera.transform.translate(new Vector3(0, 0.8, 1.0));
			scene.currentCamera.transform.rotate(new Vector3(-30, 0, 0), true, false);
			scene.currentCamera.clearColor = null;
			Laya.stage.on(Event.RESIZE, null, function():void {
				(scene.currentCamera as Camera).viewport = new Viewport(0, 0, Laya.stage.width, Laya.stage.height);
			});
			
			var directionLight:DirectionLight = scene.addChild(new DirectionLight()) as DirectionLight;
			directionLight.direction = new Vector3(0, -0.8, -1);
			directionLight.ambientColor = new Vector3(0.7, 0.6, 0.6);
			directionLight.specularColor = new Vector3(2.0, 2.0, 1.6);
			directionLight.diffuseColor = new Vector3(1, 1, 1);
			scene.shadingMode = BaseScene.PIXEL_SHADING;
			
			skinMesh = scene.addChild(new Mesh()) as Mesh;
			skinMesh.load("threeDimen/skinModel/dude/dude-him.lm");
			skinMesh.transform.localRotationEuler = new Vector3(0, 3.14, 0);
			skinAni = skinMesh.addComponent(SkinAnimations) as SkinAnimations;
			skinAni.url = "threeDimen/skinModel/dude/dude.ani";
			skinAni.play();
		
		}
	}
}
```

**Further more:**
 * [Official LayaAir samples](http://layaair.ldc.layabox.com/demo/index.html#3DBase_SkinAnimation_MultiSubMeshSample)

