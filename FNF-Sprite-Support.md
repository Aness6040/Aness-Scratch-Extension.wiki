# This is the official documentation of the **FNF Sprite Support Extension**
Allows you to implement FNF Sprites on Scratch or just implement Spritesheets with XML.

I think it only works on [Turbowarp](http://turbowarp.org) and its heirs like [Penguinmod](http://penguinmod.com). For [Sheeptester's Scratch GUI](http://sheeptester.github.io/scratch-gui/), I think it's very limited.

# Some sample scripts

## Import/Fetch Sprite File
If the menu is png, then it imports the png file which must be the spritesheet and if the menu is xml, it is to import the spritesheet data.

![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/1.png)
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/2.png)
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/3.png)

## Crop a spritesheet to get a sprite
You have to understand that this is not only used to include an **FNF** sprite on Scratch but you can also make other spritesheets for example for **Super Mario Bros.** or **Undertale** etc... _(with the xml spritesheet method used for **FNF**)._

### Now, let's move on to practice. I will take _DADDY_DEAREST_ for the example
I will use [Skins](https://extensions.turbowarp.org/Lily/Skins.js) to show the result `https://extensions.turbowarp.org/Lily/Skins.js`

### This is _DADDY_DEAREST_ Spritesheet
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/DADDY_DEAREST.png)
[Spritesheet XML Data](https://raw.githubusercontent.com/Aness6040/Aness-Scratch-Extension/main/svg/fnfspritesupport/DADDY_DEAREST.xml)


![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/4.png)

### This is the Result (WARNING: This is only the frame 'Dad idle dance0000' of _DADDY_DEAREST_)
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/5.png)


## Animating Example
This is an example of sprite animation done in spritesheet

![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/6.png)
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/7.png)

### This is the Result
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/1.gif)

## Get some XML Data
I used Penguinmod to transform the array into a Scratch list

![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/8.png)

### Result
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/9.png)
## Boolean 🤔
See if a frame or animation exists.

![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/10.png)

## Flip Image and Haxeflixel Size to Scratch Size Converter
The first block after the green flag has a string block that converts a Haxeflixel size to a Scratch size.
And the second allows you to flip either in X or Y or both.
![](https://github.com/Aness6040/Aness-Scratch-Extension/blob/main/svg/fnfspritesupport/11.png)

# Q & A
## Q: How to make a spritesheet with XML data?
A: Adobe Animate (The one who created the XML Spritesheet).
## Q: But is it a paid app?
A: Indeed, but there is a free alternative, it is [Spritesheet and XML Generator](https://gamebanana.com/tools/7136).
## Q: But I just want to test the extension. I don't want to create it myself. How do I do?
[Download](https://raw.githubusercontent.com/Aness6040/Aness-Scratch-Extension/main/svg/fnfspritesupport/scratchCat_Assets.zip) this example file, just to test.