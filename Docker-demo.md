# VTT OpenVA Docker demo

VTT OpenVA can be easily tested with example data using [Docker](https://docs.docker.com/). There are two Docker images in Docker Hub: 
* _pekkasiltanen/openvaplusr_, that contains VTT OpenVA jar-file and R with the libraries used in the visualizations and
* _pekkasiltanen/postgresopenva_, that contains PostgreSQL database with example data.

The easiest way to start the Docker images is to use [Docker compose](https://docs.docker.com/compose/). Just download [docker-compose.yml](https://github.com/pekka-siltanen/vttopenva/blob/master/docker-compose.yml) to your computer, run _docker-compose up -d_  in the same directory and open _http://localhost:8080_ in your browser. Demo user is _openvademo_ and password _a_.
You will see the main OpenVA user interface:
 
<img src="https://user-images.githubusercontent.com/8733408/74811858-0c02cb00-52fb-11ea-808c-61e58f7151b4.png" width="480">

On the top-left there are three ships whose measurements are stored in the demo database. Select one or more of the ships and one or more measurement. Selections are shown on the right and and the visualizations that are available for the selected parameters are shown in the right-bottom. Select a visualization and it wil be opened in the middle. 

Note that this demo assumes that you are running Docker on localhost. If you want to run it on external server, you have to make few changes in [application.properties](https://github.com/pekka-siltanen/vttopenva/blob/master/application.properties) used by OpenVA.