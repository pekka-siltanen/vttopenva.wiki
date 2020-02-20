# Variables API

## GET getVariables
### How to call it
http://localhost:8080/query/getVariables/2/b

### How does the response look
```
[
    {"id":137,"text":"Dead weight","description":"Dead weight","propertyType":"b","title":"deadweight"}, 
    {"id":138,"text":"Length overall","description":"Length overall","propertyType":"b","title":"length_overall"}, 
    {"id":139,"text":"Beadth extreme","description":"Beadth extreme","propertyType":"b","title":"breadth_extreme"}, 
    {"id":140,"text":"Year built","description":"Year built","propertyType":"b","title":"year_built"}, 
    {"id":169,"text":"Gross Tonnage","description":"Gross Tonnage","propertyType":"b","title":"gross_tonnage"}
]
```
### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the variable| 
|  text | report title of the variable| 
|  description| description of the variable| 
|  propertyType| type of the variable: m for measurement, i for indicator, c for calculated value, b for background  | 
|  title | title of the variable  | 


|  reportTitle| report titleof the object  | 


## GET getVariablesByOiTypeTitle
### How to call it
http://localhost:8080/query/getVariablesByOiTypeTitle/ship/m

### How does the response look
```
[
    {"id":27,"text":"Output in Propeller Shaft","description":"Product of Torque and RPM in shaft.","timeunit":"sec","propertyType":"m","title":"propeller_shaft_output"},
    {"id":6,"text":"Exhaust gas Temperature, Deviation from mean value, Cyl. _5","timeunit":"sec","propertyType":"m","title":"cyl5_exh_gas_temp_deviation"},
    {"id":14,"text":"DG_1 operation condition","timeunit":"sec","propertyType":"m","title":"DG_1_condition"},
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the variable| 
|  text | report title of the variable| 
|  description| description of the variable| 
|  propertyType| type of the variable: m for measurement, i for indicator, c for calculated value, b for background  | 
|  title | title of the variable  | 

## GET getVariableGroups
### How to call it
http://localhost:8080/query/getVariableGroups/

### How does the response look
```
[
    {"title":"main_engine_ship_variables","reportTitle":"Main eng./ship timeseries","id":9,"type":"ui"},
    {"title":"aux_engine_variables","reportTitle":"Auxiliary engine timeseries","id":10,"type":"ui"},
    {"title":"report_main_engine","reportTitle":"Main engine","id":19,"type":"report"},
    {"title":"report_aux_engines","reportTitle":"Auxiliary engines","id":20,"type":"report"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  title | title of the variable group  | | 
|  reportTitle| report title of the variable group   | 
|  id | identifier of the variable group  | 
|  type | type of the variable group ("ui" or "report") | 

## GET getVariablesByGroup

http://localhost:8080/query/getVariablesByGroup/1/10

### How does the response look
```
[
    {"id":195,"text":"Auxengine3 load percentage","description":"Average load of auxiliary engine in period ?","timeunit":"sec","propertyType":"i","title":"auxengine3_load_percentage"},
    {"id":82,"text":"DG_1 electric output","description":"electric kilowatt in generator","timeunit":"sec","propertyType":"m","title":"DG_1_power"},
    {"id":106,"text":"Auxengines running count","description":"Number of engines running","timeunit":"sec","propertyType":"i","title":"auxengines_running_count"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the variable | 
|  text | report title of the variable | 
|  description | description of the variable | 
|  timeunit| time unit of measurement frequency  | 
|  propertyType| type of the variable: m for measurement, i for indicator, c for calculated value, b for background  | 
|  title| title of the variable| 



### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the object  | 
|  oiTypeId  | identifier of the object type  | 
|  oiType| title of the object type  | 
|  text | title of the object  | 
|  description| description of the object  | 
|  reportTitle| report titleof the object  | 

## GET getCodeValues
### How to call it
http://localhost:8080/query/getCodeValues/open_close

### How does the response look
```
[
   {"id":1,"title":"closed","codeValue":"0","codesTitle":"open_close"}, 
   {"id":2,"title":"open","codeValue":"1000","codesTitle":"open_close"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the code value| 
|  codeValue | code value in db  | 
|  codesTitle | title of the code set  | 

## GET getBackgroundValues
### How to call it
http://localhost:8080/query/getBackgroundValues/139,140

### How does the response look
```
[
    {"id":10,"propTitle":"breadth_extreme","backgroundValue":14.35,"oiTitle":"ship_1"}, 
    {"id":11,"propTitle":"breadth_extreme","backgroundValue":14.35,"oiTitle":"ship_2"}, 
    {"id":12,"propTitle":"breadth_extreme","backgroundValue":14.35,"oiTitle":"ship_3"}, 
    {"id":13,"propTitle":"year_built","backgroundValue":2015.0,"oiTitle":"ship_1"}, 
    {"id":14,"propTitle":"year_built","backgroundValue":2015.0,"oiTitle":"ship_2"}, 
    {"id":15,"propTitle":"year_built","backgroundValue":2014.0,"oiTitle":"ship_3"}
]
```

### Which response data fields are provided
| field | description            |
|-----|-------------------|
|  id  | identifier of the variable  | 
|  propTitle| title of the variable  | 
|  backgroundValue| value of the variable | 
|  oiTitle | title of the object linked to the variable | 


## GET getUniqueBackgroundValues

Not used in the demo application



