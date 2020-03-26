## Base
First write your equation in [LaTeX](http://tug.ctan.org/info/undergradmath/undergradmath.pdf)
```
E=mc^2
```
Then use the [URL-encoder](https://developers.google.com/chart/interactive/docs/querylanguage#setting-the-query-in-the-data-source-url)
```
E=mc^2 => E%3Dmc%5E2
```
Finally use the google chart api
```
![](http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2)
```
this equals to :
![](http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2)

## Resize, Center the equation
If you want to resize or center the equation. This is easier to use the html version for uploading an image. ([all img properties](https://www.w3schools.com/tags/tag_img.asp))
```
<img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">
```
this equals to :
<img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">

### Align
To align the equation, you must use the align attribute of the img tag.
There is 5 value possible :
* top
* bottom
* middle
* left
* right
```
<img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2" align="middle">
```
this equals to :
<center><img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2"></center>

### Resize
