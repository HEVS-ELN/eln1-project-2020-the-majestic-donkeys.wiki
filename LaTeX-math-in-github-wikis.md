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
![](http://chart.apis.google.com/chart?cht=tx&chl=[URL-encoded LaTeX])
```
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

### Resize
To resizing an image you must use the [google chart api](https://developers.google.com/chart/infographics/docs/formulas).

| URL Parameter | Required or Optional | Description |
| ------------- |:-------------:| :-----:|
| chs=[width]x[height]      | Optional | Image size, in pixels. If you don't specify this, the size will be calculated automatically. If you specify a single value, it will be the height, and the width will be calculated for you. |

#### 20px
add &chs=20
```
<img src="http://chart.apis.google.com/chart?cht=tx&chs=20&chl=E%3Dmc%5E2">
```
<img src="http://chart.apis.google.com/chart?cht=tx&chs=20&chl=E%3Dmc%5E2">

#### 40px
add &chs=40
```
<img src="http://chart.apis.google.com/chart?cht=tx&chs=40&chl=E%3Dmc%5E2">
```
<img src="http://chart.apis.google.com/chart?cht=tx&chs=40&chl=E%3Dmc%5E2">

### Align
To align an image you must use the p html tag. ([all paragraph properties](https://www.w3schools.com/tags/tag_p.asp))

You can use align parameter :
* left
* right
* center
* justify
```
<p align="center">
  <img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">
</p>
```
<p align="center">
  <img src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">
</p>

### Add margin
to add margin you have to use the hspace hmtl attribute of the image tag.
```
<img hspace="20" src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">
```
<img hspace="20" src="http://chart.apis.google.com/chart?cht=tx&chl=E%3Dmc%5E2">


