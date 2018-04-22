**Note:** Pixel coordinates start from 1.

# Effects
## Create Image
```hs
create [a[n]] [new] image with (width %number%[( and|,)] [with] height %number%|height %number%[( and|,)] [with] width %number%)[[( and|,)] [with] b[ack]g[round] [colo[u]r] %color%] [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Creates an image with specified width, height and background color and stores the image in the given variable.
If you don't enter the background color it will create an empty transparent image.

---
## Get Image
```hs
get [the] (image|img) (of|from) (url %url%|file %path%|base[ ]64 %text%) [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Gets image from an URL, a file or a base64 code and stores the image in the given variable.

---
## Save Image
```hs
(save|write) [(image|img)] %image% to [file] %path%
```
Saves an image to a file.

---
## Create Image Text
```hs
(create|generate) [a[n]] [(image|img)] (text|string) [(with (id|name)|named)] %text% [[and] with text %text%]
```
Creates a text to write on an image with the specified ID and optional text.
<br>To create a new line you can use "\n", or `%nl%` expression from [SkQuery](https://forums.skunity.com/resources/unofficial-skquery-fork-1-6-1-12.68).
<br>You can set properties (like font, underline, background color) of this text using the [Image Text Property](https://github.com/Blueyescat/image.sk/wiki/Documentation#image-text-property) expressions.

## Write Text
```hs
(write|draw) [[(image|img)] (text|string) [(with (id|name)|named)]] %text% (on|to) [(image|img)] %image% [at [location] %number%( and|,) %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Writes a pre-created text on an image. You can specify the **lower** left corner location of the text to write.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

---
## Resize Image
```hs
resize [(image|img)] %image% to [sizes] (width %number%[( and|,)] height %number%|height %number%[( and|,)] width %number%) [(with|using) algorithm %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Resizes an image to specified width and height using the specified algorithm.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

**Algorithms:**
<br>**1:** Use the Area Averaging image scaling algorithm.
<br>**2:** Use the default image-scaling algorithm.
<br>**3:** Choose an image-scaling algorithm that gives higher priority to scaling speed than smoothness of the scaled image.
<br>**4:** Use the image scaling algorithm embodied in the [ReplicateScaleFilter](https://docs.oracle.com/javase/7/docs/api/java/awt/image/ReplicateScaleFilter.html) class.
<br>**5:** Choose an image-scaling algorithm that gives higher priority to image smoothness than scaling speed.

If you don't enter the algorithm or enter it wrong it will use the default one.

---
## Get Image Part
```hs
(get|extract) part of [(image|img)] %image% (from [location] %number%( and|,) %number% to [location] %number%( and|,) %number%|between locations %number%( and|,) %number% and %number%( and|,) %number%) [and] (store|save) [[the] result] (in|to) [variable] %variable%
```
Returns a part of the image between specified locations.

---
## Draw Image
```hs
(draw|merge|paste) [(image|img)] %image% (on|with) [image] %image% [at [location] %number%( and|,) %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Pastes an image on another. You can specify the **upper** left corner location of the image to paste.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

---
## Draw Line
```hs
draw [a] line [(with ((flat|square) (cap|edge[s])))] on [(image|img)] %image% [with width %number%][[( and|,)] [with] [colo[u]r] %object%] (from [location] %number%( and|,) %number% to [location] %number%( and|,) %number%|between locations %number%( and|,) %number% and %number%( and|,) %number%) [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Draws a line with specifed color and width on an image. By default, the line edges will be curved. If you want to make it square, enter the ``[(with (flat cap|square edge[s]))]`` part too.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

---
## Draw Oval
```hs
draw [a[n]] oval [(outline [with width %number%])] on [(image|img)] %image% with ((width [radius]|vertical radius) %number%[( and|,)] [with] (height [radius]|horizontal radius) %number%|(height [radius]|horizontal radius) %number%[( and|,)] [with] (width [radius]|vertical radius) %number%)[[( and|,)] [with] [colo[u]r] %object%] [at [[center] location] %number%( and|,) %number%] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Draws an oval or just an oval outline with specified vertical radius, horizontal radius and color on an image. The location means center location of the oval.
<br>For example if you make the vertical radius 200 then the width of the oval will ve 400.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.
<br>If you want to draw a circle, you can just make the width and height the same.

---
## Draw Polygon
```hs
draw a polygon [(outline [(with ((flat|square) (cap|(edge|corner)[s])))] [with width %number%])][[( and|,)] with [colo[u]r] %object%] on [(image|img)] %image% ((between|at)|using) ([corner] locations|vertices|vertexes|points) %numbers% [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
Draws an polygon or just its outline using specified corner locations and color on an image. 
<br>**Note:** Input corner locations will be seperated two by two, for example if you enter **`5, 10, 15, 20, 25, 30`* this will make the polygon corners **`5, 10`**, **`15, 20`** and **`25, 30`**. Yeah, the syntax might look confusing. You can use brackets to make the syntax look better. Example: **`(5 and 10), (15 and 20) and (25 and 30)`**
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

<details><summary>Example</summary><p>
 
```vb
draw a polygon outline with width 12 and with color blue on {_image} between corner locations (10 and 10), (512 and 256), (30 and 65) and (30 and 400)
```
 
</p></details>

---
## Bucket Fill
```hs
[(flood|bucket)] fill [on] [(image|img)] %image% (with|using) [replace[ment]] [colo[u]r] %color% at [location] %number%( and|,) %number% [with (tolerance %number% [percent]|%number% [percent] tolerance)] [[and] (store|save) [[the] result] (in|to) [variable] %variable%]
```
You should know what is bucket filling already. [Take this as an example.](https://media.discordapp.net/attachments/353198636194332673/437225755034779667/Recursive_Flood_Fill_4_aka.gif) This effect can be very slow, depends on the image.
<br>If you enter the variable, it will store the result in the variable. If you don't, you must enter a variable to the first expression then it will set that variable.

# Expressions
## Color
```hs
[(image|img)] colo[u]r %color%[[,] [with] ((opacity|transparency) %number% [percent]|%number% [percent] (opacity|transparency)))]
[(image|img)] colo[u]r [from] rgb[ ][\(]%-number%, %-number%, %-number%[\)][[,] [with] ((opacity|transparency) %number% [percent]|%number% [percent] (opacity|transparency)))]
[(image|img)] colo[u]r [from] hsb[ ][\(]%-number%, %-number%, %-number%[\)][[,] [with] ((opacity|transparency) %number% [percent]|%number% [percent] (opacity|transparency)))]

%color% with ((opacity|transparency) %number% [percent]|%number% [percent] (opacity|transparency))
```
Gets color object from input Skript color, RGB, HSB or HEX code and with optional opacity.

---
## Image Width/Height
```hs
[the] (width|height) of %image%
%image%'[s] (width|height)
```
Returns the width or height of an image. You can't set this, you have to use the [Resize Image](https://github.com/Blueyescat/image.sk/wiki/Documentation#resize-image) effect so you can specify what algorithm will be used to resize.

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
<br>Opacity of a color returns percentage (as a number) also can be set.

---
## Image Text Property
```hs
(text|string) of [[(image|img)] (text|string)] %text%
font[[( |-)]family] of [[(image|img)] (text|string)] %text%
#Changers: set and reset (text)

(bold|italic|underline[d]|strikethrough) [state] of [[(image|img)] (text|string)] %text%
#Changers: set and reset (boolean)

size of [[(image|img)] (text|string)] %text%
#Changers: set and reset (number)

[foreground] colo[u]r of [[(image|img)] (text|string)] %text%
background colo[u]r of [[(image|img)] (text|string)] %text%
#Changers: set and reset (image color)
```
Sets properties of a pre-created image text with ID.
<br>To create a new line on the text you can use "\n", or `%nl%` expression from [SkQuery](https://forums.skunity.com/resources/unofficial-skquery-fork-1-6-1-12.68).
---
## Image Text With ID
```hs
[the] [(image|img)] (text|string) [(with (id|name)|named)] %text%
```
Can be deleted.

---
## All Image Texts
```hs
[(all [[of] the]|the)] [(image|img)] (text|string)s
```
Can be deleted.

# Conditions
## Are Similar Colors
```hs
%color% is similar to %color% [with (tolerance %number% [percent]|%number% [percent] tolerance)]
%color% (isn't|is not) similar to %color% [with (tolerance %number% [percent]|%number% [percent] tolerance)]
```
Checks for if input colors are similar with optional tolerance.

<details><summary>Examples</summary><p>
 
```vb
if color red is similar to color red: #True

if color "FF0002" is similar to color "FF0005" with tolerance 2: #True

if color "FF0002" is similar to color "FF0008" with tolerance 2: #False
```
 
</p></details>