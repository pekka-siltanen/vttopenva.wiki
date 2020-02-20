# Object of interest REST API

## GET getObjectList/{oiTypeTitle}

### How to call it
http://localhost:8080/query/getObjectList/ship

### How does the response look
```
[
    {"id":2,"oiTypeId":1,"oiType":"ship","text":"ship_1","description":"fishery ship 1","reportTitle":"ship 1"}, 
    {"id":4,"oiTypeId":1,"oiType":"ship","text":"ship_3","description":"fishery ship 3","reportTitle":"ship 3"}, 
    {"id":3,"oiTypeId":1,"oiType":"ship","text":"ship_2","description":"fishery ship 2","reportTitle":"ship 2"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the object  | 
|  oiTypeId  | identifier of the object type  | 
|  oiType| title of the object type  | 
|  text | title of the object  | 
|  description| description of the object  | 
|  reportTitle| report titleof the object  | 

## GET getFirstLevelObjects

### How to call it
http://localhost:8080/query/getFirstLevelObjects

### How does the response look
```
[
    {"id":1,"oiTypeId":2,"oiType":"fleet","text":"fleet_1","description":"fishery fleet 1","reportTitle":"fleet 1"}
]
```
### Which response data fields are provided


## GET getChildrenByObjectId/{oiId}

### How to call it
http://localhost:8080/query/getChildrenByObjectId/1
### How does the response look
```
[
    {"id":2,"oiTypeId":1,"oiType":"ship","text":"ship_1","description":"fishery ship 1","reportTitle":"ship 1"}, 
    {"id":3,"oiTypeId":1,"oiType":"ship","text":"ship_2","description":"fishery ship 2","reportTitle":"ship 2"}, 
   {"id":4,"oiTypeId":1,"oiType":"ship","text":"ship_3","description":"fishery ship 3","reportTitle":"ship 3"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the object  | 
|  oiTypeId  | identifier of the object type  | 
|  oiType| title of the object type  | 
|  text | title of the object  | 
|  description| description of the object  | 
|  reportTitle| report titleof the object  | 

## GET getObjectHierarchy

### How to call it
http://localhost:8080/query/getObjectHierarchy/

### How does the response look
```
[
    {"id":1,"oiTypeId":2,"oiType":"fleet","text":"fleet_1","description":"fishery fleet 1","children": [
        {"id":2,"oiTypeId":1,"oiType":"ship","text":"ship_1","description":"fishery ship 1","reportTitle":"ship 1"},
        {"id":3,"oiTypeId":1,"oiType":"ship","text":"ship_2","description":"fishery ship 2","reportTitle":"ship 2"},
        {"id":4,"oiTypeId":1,"oiType":"ship","text":"ship_3","description":"fishery ship 3","reportTitle":"ship 3"}
    ],"reportTitle":"fleet 1"}
]
```


### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the object  | 
|  oiTypeId  | identifier of the object type  | 
|  oiType| title of the object type  | 
|  text | title of the object  | 
|  description| description of the object  | 
|  reportTitle| report titleof the object  | 

## GET getObjectTypes

### How to call it
http://localhost:8080/query/getObjectTypes

### How does the response look
```
[
    {"id":1,"title":"ship","reportTitle":"ship","description":"fishery ship"}, 
    {"id":2,"title":"fleet","reportTitle":"fleet","description":"fishery fleet"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the object type  | 
|  title | title of the object type  | 
|  reportTitle| report titleof the object type  |
|  description| description of the object type  | 
 