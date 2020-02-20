# OpenVA technical documentation

OpenVA is implemented as a simple browser server architecture:

<img src="https://user-images.githubusercontent.com/8733408/74825556-d23dbe80-5312-11ea-8714-c9678a24ee65.png" width="580">

## Client
Client is implemented in JavaScript, using widely used libraries such as AngularJS. In future we have plans to move from AngularJS to React.  Front-end component library is Bootstrap and interactive visualizations are written in D3.js.

Details on how to change and extend client can be found [here](https://github.com/pekka-siltanen/vttopenva/wiki/Client).

## Server
Main functionality on the server is implemented in Java, using SpringBoot framework. Server REST API is decscribed [here](https://github.com/pekka-siltanen/vttopenva/wiki/Server-API).

Analysis algorithms are implemented in R or Python. There are Java interface for starting R and Python scripts, sending parameters to them, and getting results from the scripts. Analysis interfaces are described [here](https://github.com/pekka-siltanen/vttopenva/wiki/Analysis-interfaces).

R and Python analysis scripts are stored in the OpenVA package. Details on how to write analysis scripts and how to get them available in the user interface is described [here](https://github.com/pekka-siltanen/vttopenva/wiki/Analysis-scripts).

Data to be analysed (normally measurements) is stored in OpenVA database. Database structure is described [here](https://github.com/pekka-siltanen/vttopenva/wiki/OpenVA-database).