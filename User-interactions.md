# User interaction views

The AngularJS HTML templates and corresponding controllers can be found in the folder `/src/main/resources/static/templates`. The main view for user interactions is is described in AngularJS template `templates/main.html`. It uses two views `navigation` and `visualizationArea`. `navigation` defines user interface bar on top of the user interface and `visualizationArea` describes main user interface area.

![image](https://user-images.githubusercontent.com/8733408/75150239-a3598b00-570c-11ea-8926-2085661fb6a6.png)

`navigation` view is defined in the file `templates/ui/navigation/navigation.html`. It contains application logos, texts, and `datetimehorizontal` view for selecting start and end time for the analysis. 

`visualizationArea`  is defined in the file `templates/ui/visualizationarea/visualizationArea.html`. It is composed of two views:
* `objectvariableaggregator`: `templates\ui\parameterselection\objectVariableAggregator.html` aggregates two views:
    * `objectselection`: `templates/ui/parameterselection/objectselection.html`
    * `variableselection`: `templates/ui/parameterselection/variableselection.html`
* `objectvariableselection`: `templates/ui/visualizationselection/visualizationSelectionAggregator.html` aggregates five views:
    * `selectedObjects`: `templates/ui/visualizationselection/selectedObjects.html`
    * `selectedVariables`: `templates\ui\visualizationselection\selectedVariables.html`
    * `visualizations`: `templates\ui\visualizationselection\visualizations.html`
    * `specialVisualizations`:`templates\ui\visualizationselection\specialVisualizations.html`
    * `imagetypeselection`:`templates\ui\imagetypeselection\imagetypeselection.html`

Position of the views in `visualizationArea` is shown in the image below:

![image](https://user-images.githubusercontent.com/8733408/75218535-2f1df680-57a3-11ea-9e2b-12c3a3f3f3e1.png)

# How to add new view
1. Create a new HTML template and corrsponding JavaScript controller in `/src/main/resources/static/templates` folder.
1. Add JavaScript controller filename to `src/main/resources/static/index.html`
1. Register the template and controller in `src\main\resources\static\app.js`