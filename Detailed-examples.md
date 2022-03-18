Here you can find detailed examples for the library.
# Random colour generation
```cs
using BasicAvatarGenerator;

// ...
int size = 256;

RandomColourLayer colour = new(0, 0, size, size);
Avatar myAvatar = new(size, size, colour);

myAvatar.FullGenerate("MyAvatar.png"); // You can also do myAvatar.Draw(); and myAvatar.ToFile("MyAvatar.png");
```
![TestSolidCFile256](https://user-images.githubusercontent.com/42378704/158365437-4f15ee59-2de0-424e-b175-7a0504f0a717.png)

If you want to generate a solid colour, you can also use `StaticColourLayer colour = new(x, y, width, height, Color.Cyan);`. (NOTE: the Color class requires installing the ImageSharp library.)

You can generate as many colours as you'd like!
# Stack of colours

```cs
using BasicAvatarGenerator;

// ...

int size = 256;

RandomColourLayer l0 = new(0, 0, size / 2, size / 2);
RandomColourLayer l1 = new(25, 0, size / 2, size / 2);
RandomColourLayer l2 = new(50, 0, size / 2, size / 2);
RandomColourLayer l3 = new(75, 0, size / 2, size / 2);
Avatar av = new(size, size, l0, l1, l2, l3);

av.Draw();
av.ToFile($"TestMultiFile{size}.png");
```
![TestMultiFile256](https://user-images.githubusercontent.com/42378704/158366408-e3f13de6-ab89-425a-b91d-90f0552b134b.png)

# Using images

## Single-coloured
In addition to colours, you can also add images!
You can add as many images as you want as extra arguments. For example: `RandomImageLayer exampleLayer = new(0, 0, "image0.png", "image1.png", "image2.png")`
Images from these arguments will be randomly selected from in each generation.
```cs
using BasicAvatarGenerator;

RandomImageLayer l2 = new(0, 0, "py_template.png");
RandomColourLayer l = new(0, 0, 512, 512);
Avatar av = new(512, 512, l, l2);

av.FullGenerate("avatar.png");
```
![Example](https://user-images.githubusercontent.com/42378704/158401747-ea9b082e-98d4-45a3-8780-a16c188c0472.png)

## Stacking colours behind images
```cs
using BasicAvatarGenerator;

RandomImageLayer py = new(0, 0, "py_template.png");
RandomColourLayer l = new(0, 0, 512, 512);
RandomColourLayer l2 = new(64, 0, 512, 512);
RandomColourLayer l3 = new(128, 0, 512, 512);
RandomColourLayer l4 = new(192, 0, 512, 512);
RandomColourLayer l5 = new(256, 0, 512, 512);
RandomColourLayer l6 = new(448, 0, 512, 512);
Avatar av = new(512, 512, l, l2, l3, l4, l5, l6, py);

av.FullGenerate("stacks.png");
```
![Example](https://user-images.githubusercontent.com/42378704/158406888-49cdf5db-ca89-4937-b3a7-6ad0b7983d52.png)

## Stacking images

```cs
using BasicAvatarGenerator;

RandomImageLayer py = new(-100, 0, "py_template.png");
RandomImageLayer py2 = new(0, 0, "py_template.png");
RandomImageLayer py3 = new(100, 0, "py_template.png");
Avatar av = new(512, 512, py, py2, py3);

av.FullGenerate("imageStackTest.png");
```
![Example](https://user-images.githubusercontent.com/42378704/158408551-11740fe2-e7fd-4eec-9e27-88ad328d1017.png)


# Font rendering
(Copied from a unit test at [BasicAvatarGenerator.Tests](https://github.com/4techguns/BasicAvatarGenerator/tree/master/BasicAvatarGenerator.Tests))
```cs
using SixLabors.Fonts;
using SixLabors.ImageSharp;
using BasicAvatarGenerator;

FontCollection collection = new();
FontFamily family = collection.Add("Fonts/PermanentMarker-Regular.ttf");
Font font = family.CreateFont(24, FontStyle.Italic);
            
Avatar av = new(512, 512);
DebugInfo dbg = av.GetDebugInfo();

av.AddLayer(new TextLayer(0, 0, font, 
         $"Hello world!" +
         $"\n-- DEBUG INFO --" +
         $"\nBasicAvatarGenerator v{dbg.debugVersion}" +
         $"\nSize: {dbg.imageWidth}x{dbg.imageHeight}" +
         $"\nLayers (before rendering this text): {dbg.layers.Count}", 
         Color.White)
);

av.FullGenerate("TextTest.png");
```
Output:
![TextTest](https://user-images.githubusercontent.com/42378704/159082818-0c535504-3ed1-4aeb-93bf-b756e118474e.png)

