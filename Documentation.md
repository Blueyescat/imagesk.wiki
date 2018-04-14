# Effects
## Create Image
```hs
create [a[n]] [new] image with (0¦width %number%[( and|,)] [with] height %number%|1¦height %number%[( and|,)] [with] width %number%)[[( and|,)] [with] b[ack]g[round] %color%] [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Creates an image with specified width, height and background color and stores the image in the given variable.
If you don't enter the background color it will create an empty transparent image.

---
## Get Image
```hs
get [the] (image|img) (of|from) (0¦url %url%|1¦file %path%|2¦base[ ]64 %string%) [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Gets image from an URL, a file or a base64 code and stores the image in the given variable.

---
## Save Image
```hs
(save|write) [(image|img)] %image% to [file] %path%
```
Saves an image to a file.

---
## Resize Image
```hs
resize [(image|img)] %image% to [sizes] (0¦width %number%[( and|,)] height %number%|1¦height %number%[( and|,)] width %number%) [(with|using) algorithm %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Resizes an image to specified width and height using the specified algorithm.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

**Algorithms:**
<br>**1:** Use the Area Averaging image scaling algorithm.
<br>**2:** Use the default image-scaling algorithm.
<br>**3:** Choose an image-scaling algorithm that gives higher priority to scaling speed than smoothness of the scaled image.
<br>**4:** Use the image scaling algorithm embodied in the ReplicateScaleFilter class.
<br>**5:** Choose an image-scaling algorithm that gives higher priority to image smoothness than scaling speed.

If you don't enter the algorithm or enter it wrong it will use the default one.

---
## Get Image Part
```hs
(get|extract) part of [(image|img)] %image% (0¦from [location] %number%( and|,) %number% to [location] %number%( and|,) %number%|1¦between locations %number%( and|,) %number% and %number%( and|,) %number%) [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Returns a part of the image between specified locations.

---
## Draw Image
```hs
(draw|merge|paste) [(image|img)] %image% (on|with) [image] %image% [at [location] %number%( and|,) %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Pastes an image on another. You can specify the left top location to paste.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

# Expressions
## Color
```hs
[(image|img)] colo[u]r (0¦%-color%|1¦[hex] %-string%|2¦[rgb] [\(]%-number%, %-number%, %-number%[\)])[[,] [with] ((opacity|transparency) %-number% [percent]|%-number% [percent] (opacity|transparency)))]

%color% with ((opacity|transparency) %-number% [percent]|%-number% [percent] (opacity|transparency))
```
Gets color object from input Skript color, RGB code or HEX code and with optional opacity.

---
## Image Width/Height
```hs
[the] (0¦width|1¦height) of %image%
%image%'[s] (0¦width|1¦height)
```
Returns the width or height of an image. You can't set this, you have to use the Resize Image effect so you can specify what algorithm will be used to resize.

---
## Pixel Color
```hs
[the] [colo[u]r of] pixel [at [location]] %number%( and|,) %number% of %image%
%image%'[s] [colo[u]r of] pixel [at [location]] %number%( and|,) %number%
```
Returns the color of a specified pixel on a image, can be set or deleted. Deleting makes it transparent pixel.

---
## Image/Color Opacity
```hs
[the] (opacity|transparency) of %image/color%
%image/color%'[s] (opacity|transparency)
```
Opacity of an image doesn't return anything, but can be set.
Opacity of a color returns a percentage (as a number) also can be set.
