# Visualizations API

## GET {analysisName}/params
### How to call it
http://localhost:8080/query/Histogram/params?oiids=2&varids=194&starttime=2017-09-29%2017:49:14&endtime=2017-10-31%2009:25:12.100&timeunit=hour&imagetype=raster&oitype=ship

### How does the response look
```
{"image":"http:\/\/localhost:8080\/files\/572a1400-f1cb-4215-ae53-de7a1674d14f.png","imagetype":"raster","title":"Histogram",width":600,"height":600}
```
### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  image  | url of the image created | 
|  imagetype | type of the image requested. Possible types are: raster, vector, data, pdf and interactive | 
|  title| title of the visualization | 
|  width| width of the image  | 
|  height| heightof the image  | 

Thre are also visualization-specific response data fields for creating interactive visualizations.


## GET getVisualisationCandidates/

### How to call it
http://localhost:8080/query/getVisualisationCandidates/2/194/Demo%20application

### How does the response look
```
[
    {"id":33,"text":"AuxLoadAverageBar","method":"AuxLoadAverageBar","title":"Aux.eng. load percentages","engine":"openva","formats":[]},
    {"id":28,"text":"BoxPlot","method":"BoxPlot","title":"Box plot","engine":"openva","formats":[]},
    {"id":8,"text":"MultiOiContour","method":"MultiOiContour","title":"Contour","engine":"openva","formats":[]}
]
```
### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the visualization | 
|  text | title of the variable| 
|  method | visualization method| 
|  title| report title of the visualization  | 
|  engine | analytics engine name  | 
|  formats | available visualization formats (not used in demo app)  |

