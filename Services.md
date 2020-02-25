# Services
Services that the user interface views use are located in the folder `src/main/resources/static/services`.

## configurationService
`services/configurationservice.js`<br/>
configurationService implements the following functions:
* getConfigurationInfo: get configuration information for the user interface: edit this funciton to set glbal parameters used in the UI. The parameters are:
    * `oiSelectionUi`: object selection ui type, either `list` or `hierarchy`
    * applicationTitle: title if the application. Must be one of the titles in `application ` database table,
    * oitype: type of the objects to be analysed. Must be one of the titles in `oitype` database table,
    * oiTypeId: id of the oitype above,
    * initTimeRange: time in seconds range for openning visualizations, e.g. show opening visualization for three weeks time before last measurement time: set initTimeRange to 21\*24\*60\*60
    * specialVisualizations: list of vizualizations shown in `specialVisualizations `view. Must be `method `of `visualization` table.
    * variableGroups: list of variable groups shown in `variableselection`. Must be `title` of `property_group `table.
    * startTime: first measurement timestamp. This is set by `updateStartEndTime` function.
    * endTime: last measurement timestamp. This is set by `updateStartEndTime` function. 
* updateStartEndTime: update the configuration information with current minimum and maximum timestamps from database

## parameterservice
`services/parameterservice.js`<br/>
`parameterservice`stores parameters that the user selects from UI and that are needed when running analysis.

* `addSelectedVar`: add the the selected variable to list of selected variables. This will be removed in future. `removeSelectedVar`: remove selected variable from list of selected variables. This will be removed in future.
* `getVariables`: get list of selected variables. This will be removed in future.
* `clearVariables`: delete all from list of selected variables
<br/>  
 
* `addSelectedOi`:  add the the selected object to list of selected objects. This will be removed in future.
* `removeSelectedOi`: remove selected object from list of selected objects. This will be removed in future.
* `getObjects`: get list of selected objects. This will be removed in future.
* `clearObjects`:  delete all from list of selected variables. This will be removed in future.       
<br/> 

* `addSelectedParameter`: add selected parameter (object or variable) to list of selected parameters (this is preffered in the future over separate lists for varaiables and objects)
* `removeSelectedParameter`: remove selected parameter  object or variable) from list of selected parameters.  
* `getParameters`: get list of selected parameters
* `getParametersByType`: get list of selected parameters by type: type one of "b" (background), "m" (measurement), "i" (indicator), "oi": object of interest      
* `clearParameters`: delete from list of selected parameters by type:  type "all" or one of above
<br/>	
	      
* `setStartDateTime`: set start time for analysis
* `setEndDateTime`: set end time for analysis 
<br/>

* `getStartDateTime`: set end time for analysis
* `getEndDateTime`: get end time for analysis
<br/>

* `getTimeUnit`: set time unit for analysis
* `setTimeUnit`: get time unit for analysis
<br/> 

* `getImageType`: get image type for analysis.
* `setImageType`: set image type for analysis. Possible values are: rawdata, pdf, interactive, raster, vector 
<br/>   

* `getVisualizationMethod`: get visualization method.
* `setVisualizationMethod`: set visualization method for analysis. Must be one of the mathod -field values in visualization table
<br/> 
     
* `getVisualizationTitle`: set visualization title 
* `setVisualizationTitle`: set visualization title for analysis.
<br/>  
    
* `setSpecialVisualizations`: set list of special visualization candidates
* `getSpecialVisualizations`: get list of special visualization candidates

## metadataService
`services/metadataservice.js`
* `getVisualizationCandidates`: provides visualization candidates for selected parameters
* `getVariables`: provides variables of selected object
* `getVariablesByOiTypeTitle`: provides all the objects of selected object type 
* `getVariableGroups`: provides all variable groups
* `getVariablesByGroup`: provides variables of selected oitype and group
* `getObjectList`: provides all the objects of selected object type 
* `getObjectHierarchy`: provides object hierarchy
* `getCodeValues`: provides code values of given code
* `getUniqueBackgroundValues`: provides background variable values of given properties
* `getMaxMinDateTime`: get minimum and maximum time stamps for measurements

## analysisService
`services/analyticsservice.js`
* `run`: run analysis of selected method and parameters
* `cancel`: cancel latest analysis

## visualizationService
`services/visualizationservice.js`
* `add`: add new visualization to `visualizationView`
* `get`: get list of visualizations in `visualizationView`
* `run`: run new visualization task
* `addOpeningVisualizations`: add opening visualizations that are shown when UI is opened
* `startSpinner`: Start spinner in the middle of UI
* `endSpinner`: End spinner
