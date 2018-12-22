You can send your example codes to me on Discord (**`Blueyescat#0733`**) in direct messages!

### Example 1 - Resizing Images
```vb
get image from url "https://image.ibb.co/fcOq9H/8YjB0k.jpg" and store the result to variable {_image}
set {_width} to width of {_image}
set {_height} to height of {_image}
resize {_image} to width ({_width} / 2) and height ({_height} / 2) and store the result in {_a2}
resize {_image} to width ({_width} / 2) and height ({_height} / 2) using algorithm 5 and store the result in {_a5}
save {_a2} to "algrotihm-2.png"
save {_a5} to "algrotihm-5.png"
```
Gets an image from an URL and resizes it to half-sizes using two different algorithms.
<br>Want to see the differences between the algorithms? [Base Image](https://image.ibb.co/fcOq9H/8YjB0k.jpg) - [Algorithm 2](https://image.ibb.co/daKDUH/JQj1dE.png) - [Algorithm 5](https://image.ibb.co/i4Lywx/OojgJ3.png)

---
### Example 2 - Meme Generator
This code also registers a custom effect for generate meme code, because custom effects supports delay.
<br>It will register Impact font from the specified file in line 2. By default, it is `impact.ttf` file in `fonts` folder in the server folder. The font will be unregistered when the server stops. If you are sure about if Impact font is already installed in the operating system, you can remove the register font code if you want.
<br>The algorithm supports new lines. Will create the 2nd line if the text is too long, also will make the text smaller automatically.
<br>
<br>The code below must be loaded before using it, also must be loaded after `!image.sk`, so putting it in a Skript file like `!memeGen.sk` is fine.
<br>
<br>Download Impact.ttf: https://drive.google.com/file/d/1nfX3M46ehhiiyt8hPC2E3eR1NU2ohBq3/view?usp=sharing
<details><summary>Code</summary><p>

```vb
on load:
	register font from file "fonts/impact.ttf"

effect (generate|create|make) meme (with|using) [(image|img)] %object% (and [with]|[and] with) lines %strings%:
	trigger:
		delay the current effect
		set {_image} to expression-1
		set {_imageWidth} to image width of {_image}
		set {_imageHeight} to image height of {_image}
		set {_lines::*} to expressions-2
		create an image text with id "line"
		set font of "line" to "Impact"
		set bold state of "line" to on
		loop {_lines::*}:
			add 1 to {_line}
			if {_line} is not 1 or 2:
				stop loop
			if loop-value is not "":
				delete {_line2}
				set {_x} to loop-value
				delete {_spaces::*}
				loop numbers between 0 and length of {_x} - 1:
					if "%{_x}.charAt(loop-number)%" is " ":
						add loop-number to {_spaces::*}
				if size of {_spaces::*} is greater than 4:
					set {_d} to rounded up size of {_spaces::*} / 2
					set {_x} to "%subtext of {_x} from character 1 to {_spaces::%{_d}%}%\n%subtext of {_x} from character {_spaces::%{_d}%} + 2 to length of {_x}%"
				set {_texts::*} to ...{_x}.split("\n|\\n")
				if size of {_texts::*} is greater than 1:
					loop {_texts::*}:
						add length of loop-value-2 to {_length::*}
					set {_length::*} to sorted {_length::*}
					loop {_texts::*}:
						add 1 to {_longestLine}
						if length of loop-value-2 is last element of {_length::*}:
							stop loop
				else:
					set {_longestLine} to 1
				loop {_texts::*}:
					add 1 to {_line2}
					if {_line2} is 1:
						set text of "line" to {_texts::%{_longestLine}%} in upper case
						set size of "line" to 85
						set outline width of "line" to 3.6
						set {_textWidth} to width of "line"
						while {_textWidth} is greater than {_imageWidth}:
							remove 2 from size of "line"
							remove 0.1 from outline width of "line"
							set {_textWidth} to width of "line"
					set text of "line" to "%loop-value-2%" in upper case
					set {_textWidth} to width of "line"
					set {_x} to ({_imageWidth} - {_textWidth}) / 2
					if {_line} and {_line2} is 1:
						set {_y} to 10
					else if {_line} is 2:
						set {_y} to {_imageHeight} - (ascent of "line" + 20)
					if {_line2} is not 1:
						if {_line} is 1:
							add height of "line" - 8 to {_y}
					if {_line} is not 1:
						loop size of {_texts::*} - {_line2} times:
							remove height of "line" - 8 from {_y}
					if outline width of "line" is -0:
						set outline width of "line" to 0
					write "line" on {_image} at location {_x}, {_y}
		delete image text with id "line"
		continue
```

</p></details>

<br>**Syntax**
```autohotkey
(generate|create|make) meme (with|using) [(image|img)] %image% (and [with]|[and] with) lines %texts%
```

<details><summary>Example Usage</summary><p>

```vb
get image from url "https://image.ibb.co/mqxW9H/disaster_girl.jpg"
make meme using the image with lines "my neighbors used to listen to justin bieber" and "now they don't"
save the image to "memes/justin.png"
```

</p></details>

<br>The example code will create this meme: [https://image.ibb.co/edtSGx/justin.png](https://image.ibb.co/edtSGx/justin.png) Looks pretty good.

---
### Example 3 - Discord User Stats Card

Simple code that generates Discord user stats card. This is a template, not a full Discord stats system. But it calculates something such as size of the progress bar.

**Code:** [Click Here](https://gist.githubusercontent.com/Blueyescat/5a9750a7aafef28cfc40f9c2eb40aff7/raw/4a24f2ae0905e452c24cec7fd223eab13dcb8681/gistfile1.txt)

**Preview**

![Preview](https://i.ibb.co/tCmvKdt/test.png)

**See Also:** [Upload Image to Discord Effect](https://github.com/Blueyescat/image.sk/wiki/Documentation#upload-image-to-discord-vixio)