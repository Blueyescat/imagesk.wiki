You can send your example codes to me on Discord (**`Blueyescat#0733`**) in direct messages!

### Example 1
```vb
get image from url "http://i.hizliresim.com/8YjB0k.jpg" and store the result to variable {_image}
set {_width} to width of {_image}
set {_height} to height of {_image}
resize {_image} to width ({_width} / 2) and height ({_height} / 2) and store the result in {_a2}
resize {_image} to width ({_width} / 2) and height ({_height} / 2) using algorithm 5 and store the result in {_a5}
save {_a2} to "algrotihm-2.png"
save {_a5} to "algrotihm-5.png"
```
Gets an image from an URL and resizes it to half-sizes using two different algorithms.
<br>Want to see the differences between the algortihms? [Base Image](http://i.hizliresim.com/8YjB0k.jpg) - [Algorithm 2](http://i.hizliresim.com/JQj1dE.png) - [Algorithm 5](http://i.hizliresim.com/OojgJ3.png)

---
