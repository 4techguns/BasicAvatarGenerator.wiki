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
