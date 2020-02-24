# Client overview

Logical structure of the client side code is shown in the image belove:

![Client structure](https://user-images.githubusercontent.com/8733408/75131037-cd458a00-56d9-11ea-85bf-2d7cadd1c3c1.png)

_User interactions_ are implemented as AngularJS HTML templates and the corresponding controllers. The source code is located in folder `/src/main/resources/static/templates/ui` and it is described in detail [here](https://github.com/pekka-siltanen/vttopenva/wiki/User-interactions).

_Visualizations_ can be static visualizations that are generated on the server or interactive visualizations generated on client, using e,g, D3.js. The source code is located in folder `/src/main/resources/static/templates/visualizations` and it is described in detail [here](https://github.com/pekka-siltanen/vttopenva/wiki/Visualizations).

_Services_ store user selections and communicate with server REST API. They are implemented as ANgularJS services. The source code is located in folder `/src/main/resources/static/services` and it is described in detail [here](https://github.com/pekka-siltanen/vttopenva/wiki/Services). 


