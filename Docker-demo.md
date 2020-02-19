# VTT OpenVA Docker demo

VTT OpenVA can be easily tested with example data using [Dokcer](https://docs.docker.com/). There are two Docker images in Dcoker Hub: 
* _pekkasiltanen/openvaplusr_, that contains VTT OpenVA jar-file and R with the libraries used in the visualizations and
* _pekkasiltanen/postgresopenva_, that contains PostgreSQL database with example data.

The easiest way to start the Docker images is to use [Docker compose](https://docs.docker.com/compose/). Just download [docker-compose.yml](https://github.com/pekka-siltanen/vttopenva/blob/master/docker-compose.yml) to your computer and run 