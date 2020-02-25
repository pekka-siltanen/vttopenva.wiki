# Server API

The Server API offers a set of API calls that allow you to get data from OpenVA database. Currently API does not support updating the database. In practice datyabase is populated using SQL commands from Python or R scripts. These scripts are not part of this Open Source release. There are plans to implement update API in the future.

## Object of interest API

This API offers methods for getting object of interest related information from the database.

`Java class: fi.vtt.openva.controller.OiRESTController`  

| Request                           |  Description                                  |
|-----------------------------------|-----------------------------------------------|
| [GET getObjectList/{oiTypeTitle}](https://github.com/pekka-siltanen/vttopenva/wiki/Object-of-interest-REST-API/#user-content-get-getobjectlistoitypetitle)   | provides all the objects of given object type |
| [GET getFirstLevelObjects](https://github.com/pekka-siltanen/vttopenva/wiki/Object-of-interest-REST-API/#user-content-get-getfirstlevelobjects)        | provides all object that do not have parents  |
| [GET getChildrenByObjectId/{oiId}}](https://github.com/pekka-siltanen/vttopenva/wiki/Object-of-interest-REST-API/#user-content-get-getchildrenbyobjectidoiid)  | provides all children of a given object       |
| [GET getObjectHierarchy](https://github.com/pekka-siltanen/vttopenva/wiki/Object-of-interest-REST-API/document.querySelector("#user-content-get-getobjecthierarchy"))            | provides object hierarchy                     |
| [GET getObjectTypes](https://github.com/pekka-siltanen/vttopenva/wiki/Object-of-interest-REST-API/#user-content-get-getobjecttypes)                | provides object types                         |
       
## Variables API

This API offers methods for getting varaiables related information from the database.

`Java class: fi.vtt.openva.controller.VariableRESTController` 

| Request |  Description |
|---------|--------------|
| [GET getVariables/{oisId}/{propertyType}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getvariables)  | provides variables of given object and propertytype |
| [GET getVariablesByOiTypeTitle/{oiTypeTitle}/{propertyType}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getvariablesbyoitypetitle)  | provides all the objects of given object type and property type |
| [GET getVariableGroups](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getvariablegroups)         | provides all variable groups |
| [GET getVariablesByGroup/{oiTypeId}/{groupId}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getvariablesbygroup)  | provides variables of given oitype and group|
| [GET getCodeValues/{codeTitle}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getcodevalues)           | provides code values of given code |
| [GET getBackgroundValues/{typePropIds}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getbackgroundvalues)               | provides background variables values of given properties|
| [GET getUniqueBackgroundValues/{typeTitle}/{codesTitle}](https://github.com/pekka-siltanen/vttopenva/wiki/Variables-API/#user-content-get-getuniquebackgroundvalues) | not used|

## Visualizations API

This API offers methods for getting variables related information from the database.

`Java class: fi.vtt.openva.controller.VisualizationRESTController` 

| Request |  Description |
|---------|--------------|
| [GET {analysisName}/params?param1=value1&param2=value2...](https://github.com/pekka-siltanen/vttopenva/wiki/Visualizations-API/#user-content-get-analysisnameparams) |  runs given analysis with parameters in params-list |
| [GET cancelAnalysis |  |  stops the latest ananalysis task |
| [GET getVisualisationCandidates/{ois}/{vars}/{applicationTitle}](https://github.com/pekka-siltanen/vttopenva/wiki/Visualizations-API/#user-content-get-getvisualisationcandidates) |  provides visualization candidates for given objects, variables and application |

## Access API

This API offers methods for getting access information from database.

`Java class: fi.vtt.openva.controller.AccessRESTController` 
| Request |  Description |
|---------|--------------|
| [GET user](https://github.com/pekka-siltanen/vttopenva/wiki/Access-API/#user-content-get-user) |  provides information of current user |