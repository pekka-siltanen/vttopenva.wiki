# OpenVA database

## Data model

OpenVA data model  is shown in the data model in  the figure below. Each table is described in detail in the subsequent chapters.
![Datamodel](https://user-images.githubusercontent.com/8733408/74835542-3f0e8400-5326-11ea-89af-a491a1786542.png)

## 1. application

application-table defines the application. It stores the application identifier, name description and first and last timestamp in the measurements data.
| id  |  title            | description       | max_time               | min_time               |
|-----|-------------------|-------------------|------------------------|------------------------|
|  1  | Demo application  | Demo application  | 2017-10-31 09:25:12.1  | 2017-09-29 17:49:14.0  |

## 2. oitype and oitype\_relation

oitype - an abbreviation of &quot;object of interest type&quot; - means an entity that is measured and analysed. For example, it can be a device, a building, environment or person.   There can be several different object of interest types in one application.

In the example the object of interest types are fishing fleet and ship:

| id | application_id | title | report_title | description    |
|----|----------------|-------|--------------|----------------|
| 1  | 1              |  ship | ship         | fishery ship   |
| 2  | 1              |  fleet| fleet        | fishery fleet  |

oitype\_relation -table defines hierarchies between the oitypes.

In the example, ships belong to a fleet.

| id | parent_oitype_id | child_oitype_id | parent_title | child_title | title      | relationtype | root_relation |
|----|------------------|-----------------|--------------|-------------|------------|--------------|---------------|
| 1  | 2                | 1               | fleet        | ship        | fleet_ship | hier         | TRUE          |

## 3. **oitype\_property**

oitype\_property table defines the  properties that  the object of interest types can have.

The properties can be

- measurements
- static background properties or
- calculated values and  indicators  combining several properties.

The fields of the property definitions are used in OpenVA to suggest suitable analysis and visualizations for the user, in data preprocessing for analysis, and creation of the visualizations.

The property definition contains

- _oitype\_id, oitype\_title_:   defines the oitype the properties belong to, e.g. properties of a ship
- titles of the property:  _title_ is for internal use (no blancos, no scandics), _report\_title_ is a shown to user in user interface, _source title_ is the title used in the original data source
- description, free text
- _data\_source_: defines the origin of the data
- _variabletype_: a property is either  timeseries or a single value  (ts/nots)
- _propertytype_: a property is either measurement, background value, calculated value or indicator value(b/c/m/i)
- _datatype_: defines weather the property data is nominal, ordinal of quantitative, datetime or sth else (nom/ord/quant/time/other)
- _quanttype_: if datatype is quantitative, is it either  decimal or integer (integer/decimal)
- _measurementype_: if datatype is quantitative, the values are either  absolute or cumulative (abs/cum/other)
- _numunit_: unit for quantitative data
- the _codes\_id_ and _codes\_title_:  link to the codeset related to the property, used with nominal/ordinal variables
- _lowerlimit_, _upperlimit_: range limits for quantitative measurements
- _alarm\_lowerlimit_ and _alarm\_upperlimit_, _alarm level_: limits and definition for alarms values, for quantitative data
- _outlier\_lowerlimit outlier\_upperlimit_: limits of outlier values for quantitative data
- _goalvalue, goalvalue\_high, goalvalue\_type_: limits and definition for goalvalues, for quantitative data
- _referencevalue, referencevalue\_type, referencevalue\_high:_ limits and definition for reference values, for quantitative data
- _frequency_: measurement frequency for timeseries data
- _time\_unit_, time unit of measurements
- _plottype_: is mean or sum used in aggregated values

Example:

| id  | oitype_id | oitype_title | title             | report_title                     | source_title             | description                                                          | data_source | variabletype | propertytype | datatype | quanttype | numunit | codes_id | codes_title | lowerlimit | upperlimit | alarm_lowerlimit | alarm_upperlimit | outlier_lowerlimit | outlier_upperlimit | alarm_level | goalvalue | referencevalue | measurementtype | time_unit | frequency | referenvalue_type | goalvalue_type | goalvalue_high | referencevalue_high | plottype |
|-----|-----------|--------------|-------------------|----------------------------------|--------------------------|----------------------------------------------------------------------|-------------|--------------|--------------|----------|-----------|---------|----------|-------------|------------|------------|------------------|------------------|--------------------|--------------------|-------------|-----------|----------------|-----------------|-----------|-----------|-------------------|----------------|----------------|---------------------|----------|
| 311 | 2         | ship         | ME_FO_consumption | Main Engine Fuel Oil Consumption | CONSUMO PRINCIPAL (KG/H) | Fuel Oil consumption values are used for energy efficiency analysis. | vaf pems    | ts           | m            | quant    | desimal   | KG/H    |          | -           | 0.0        | 1500.0     |                  |                  | -100.0             | 1500.0             |             |           | 739.8          | abs             | sec       | 10        | value             | nogoal         |                |                     | mean     |
# 4. property\_group and group\_member

Property groups can be used to categorize properties.   group\_member -table links properties to property groups. One property can belong to several property groups.

property\_group

| id | title              |     report_title         | description                   |
|----|--------------------|--------------------------|-------------------------------|
| 10 | me_measurements    | Main engine measurements | Measurements from main engine |

group\_member

| id | oitype_property_id | oitype_property_title | property_group_id | property_group_title |
|----|--------------------|-----------------------|-------------------|----------------------|
| 20 | 40                 | me_thrust             | 10                | me_measurements      |

## 5. objectofinterest and oi\_relation

objectofinterest is an instance of oitype. They are the real objects that are monitored. In the example the objects of interest are three ships and the fleet they belong to.

Example.

| id | oitype_id | oitype_title | title      | report_title  | source_title | description                 |
|----|-----------|--------------|------------|---------------|--------------|-----------------------------|
| 4  | 2         | fleet        | ship_fleet | Fishery fleet | -            | DataBio project demo fleet  |
| 1  | 1         | ship         | ship_1     | Ship 1        | Ship 1       | Fishery ship                |
| 2  | 1         | ship         | ship_2     | Ship 2        | Ship 2       | Fishery ship                |
| 3  | 1         | ship         | ship_3     | Ship 3        | Ship 3       | Fishery ship                |

oi\_relation defines the relationships between object of interest. It implements the hierarchies defined in oitype\_relation.

Example.

| id | parent_oi_id | parent_title | child_oi_id | child_title | relationtype | oitype_relation_id | oitype_relation_title |
|----|--------------|--------------|-------------|-------------|--------------|--------------------|-----------------------|
| 1  | 4            | ship_fleet   | 1           | ship_1      | hier         | 1                  | fleet_ship            |
| 2  | 4            | ship_fleet   | 2           | ship_2      | hier         | 1                  | fleet_ship            |
| 3  | 4            | ship_fleet   | 3           | ship_3      | hier         | 1                  | fleet_ship            |

## 6. oi\_measuredproperty

oi\_measuredproperty -table links objects of interest together with  timeseries properties (=measurements). The data source, lower- and  upperlimits, alarm- and outlier limits, goal- and referencevalue and measurement frequencies can be redefined for each objectofinterest.

| id   | oitype_property_id | oitype_property_title | oitype_property_source_title | oi_id | oi_title | oi_source_title | data_source | lowerlimit | upperlimit | alarm_lowerlimit | alarm_upperlimit | outlier_lowerlimit | outlier_upperlimit | alarm_level | goalvalue | referencevalue | frequency | time_unit |
|------|--------------------|-----------------------|------------------------------|-------|----------|-----------------|-------------|------------|------------|------------------|------------------|--------------------|--------------------|-------------|-----------|----------------|-----------|-----------|
| 1373 | 311                | ME_FO_consumption     | CONSUMO PRINCIPAL (KG/H)     | 3     | ship_3   | ship_3          | vaf pems    | 0.0        | 1500.0     | <null>           | <null>           | -100.0             | 1500.0             | <null>      | <null>    | 700.0          | 10        | sec       |

## 7. oi\_measuredproperty\_value

oi\_measuredproperty\_value -table contains the real measurements. The measurements are timestamped and linked to the oi\_measuredproperty\_value -table that tells the objectofinterest and the oitype\_property the measurements is related to.

Example:

| id       | oi_measuredproperty_id | measurement_value | measurement_time |
|----------|------------------------|-------------------|------------------|
| 68873112 | 1137                   | 0.0               | 3.5.2017 3:50    |
| 68873114 | 1137                   | 0.0               | 3.5.2017 3:51    |
| 68873115 | 1137                   | 0.0               | 3.5.2017 3:51    |

oi\_measuredproperty\_value -table is often partitioned to several tables so that each objectofinterest/oitype\_property -combination has own table for its measurement values. In the example database, e.g. ME_FO_consumption -values for ship_1 are stored in table ship_1_ME_FO_consumption. 

## 8.oi\_backgroundproperty\_value

oi\_backgroundproperty\_table contains the static background values of an object of interest.

| id | oitype_property_id | oitype_property_title | oi_id | oi_title | background_value             4  |
|----|--------------------|-----------------------|-------|----------|---------------------------------|
| 1  | 100                | fish_tank_amout       | 3     | ship_3   | 4                               |


## 9. codes and codevalues

codes-table defines the codesets that are available in the system.

| id | title           | description               |
|----|-----------------|---------------------------|
| 1  | open_close      | valve is open or closed   |
| 2  | stopped_running | engine stopped of running |
| 3  | yes_no          | doing sth or not          |

codevalue\_table defines the actual codevalues of each codeset.

| id | codes_id | codes_title     | code_value | title   |
|----|----------|-----------------|------------|---------|
| 1  | 1        | open_close      | 0          | closed  |
| 2  | 1        | open_close      | 1000       | open    |
| 3  | 2        | stopped_running | 0          | stopped |
| 4  | 2        | stopped_running | 1          | running |
| 5  | 3        | yes_no          | 1          | yes     |
| 6  | 3        | yes_no          | 0          | no      |

## 10. visualization

visualization -table contains information needed to select visualization methods that are available for the parameters taht thh user selected. The parameters that affect the selection are e.g. number of objects, number of variables and properties of the variables.

The table columns are the following
* id
* method: name of the analysis method to run. Equals name of the R or Python-script,
* title: name of the analysis methods that is shown to the user,
* oitypetitle: type of selected object(s),
* oitypecount: number of selected objects. Possible values are `ONE, ONE_PLUS, TWO, ONE_PLUS_RELATION`,
* oismin: minimum number of selected objects,	
* oismax: maximum number of selected objects,
* propertymin: minimum number of selected variables,	
* propertymax: maximum number of selected variables,
* datatype: type of the selected variables (nominal vs. quantitative). Possible values are: `QUANT, NOM, QUANT\_INTEGER, ORD`,
* propertytype: type of selected variables (time-series of not). Possible values are: `TS, NOTS`,	
* engine: visalizatioengine used to run analysis. Should be `openva`, until new engines are implemented.	
* application_title, title of application in application -table. Several applications may use same db and have different visualizations,	
* formats: available output formats for analysis result. Possible values are: `rawdata, pdf, interactive, raster, vector`. 	
* oitype_property: not used	
* oitype_property_value: not used	
* quanttype: not used

| id | method         | title        | oitypetitle | oitypecount | oismin | oismax | propertymin | propertymax | datatype      | propertytype | engine | application_title | formats | oitype_property | oitype_property_value | quanttype |
|----|----------------|--------------|-------------|-------------|--------|--------|-------------|-------------|---------------|--------------|--------|-------------------|---------|-----------------|-----------------------|-----------|
| 1  | Barchart       | Bar chart    |             | ONE         | 1      |        | 1           | 1           | NOM           |              | openva | Demo application  |         |                 |                       |           |
| 2  | Barchart       | Bar chart    |             | ONE         | 2      |        | 1           | 1           | QUANT_INTEGER |              | openva | Demo application  |         |                 |                       |           |
| 3  | Rawdata        | Raw data     |             | ONE         | 1      |        | 1           | 1           | QUANT         | NOTS         | openva | Demo application  |         |                 |                       |           |
| 4  | Histogram      | Histogram    |             | ONE         | 1      |        | 1           | 1           | QUANT         | TS           | openva | Demo application  |         |                 |                       |           |
| 8  | MultiOiContour | Contour      |             | ONE         | 1      |        | 1           | 1           | QUANT         | TS           | openva | Demo application  |         |                 |                       |           |
| 9  | Scatterplot    | Scatter plot |             | ONE         | 2      |        | 2           | 2           | QUANT         | NOTS         | openva | Demo application  |         |                 |                       |           |

## 11. account

User accounts

* username: name of the user,
* password: password strored using BCrypt strong hashing function,

| id | username   | password                                                     | enabled |
|----|------------|--------------------------------------------------------------|---------|
| 1  | openvademo | $2a$11$O4LMKrxkYQcJA.V9HKA.EOqtbmJiYwH3jtxi86kadoF3x9w7ffs3u |         |
