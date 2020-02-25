# Services
Services that the user interface views use are located in the folder `src/main/resources/static/services`.

## configurationService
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

## metadataService

## analysisService

## visualizationService