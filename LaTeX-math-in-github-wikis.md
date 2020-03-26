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