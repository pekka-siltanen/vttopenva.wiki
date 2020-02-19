# VTT OpenVA Docker demo

VTT OpenVA can be easily tested with example data using [Docker](https://docs.docker.com/). There are two Docker images in Docker Hub: 
* _pekkasiltanen/openvaplusr_, that contains VTT OpenVA jar-file and R with the libraries used in the visualizations and
* _pekkasiltanen/postgresopenva_, that contains PostgreSQL database with example data.

The easiest way to start the Docker images is to use [Docker compose](https://docs.docker.com/compose/). Just download [docker-compose.yml](https://github.com/pekka-siltanen/vttopenva/blob/master/docker-compose.yml) to your computer, run `docker-compose up -d ` in the same directory and open _http://localhost:8080_ in your browser. Demo user is _openvademo_ and password _a_.
You will see the main OpenVA user interface:
 
<img src="https://user-images.githubusercontent.com/8733408/74811858-0c02cb00-52fb-11ea-808c-61e58f7151b4.png" width="480">

On the top-left there are three ships whose measurements are stored in the demo database. Select one or more of the ships and one or more measurement. Selections are shown on the right and and the visualizations that are available for the selected parameters are shown in the right-bottom. Select a visualization and it wil be opened in the middle. 

Note that this demo assumes that you are running Docker on localhost. If you want to run it on external server, you have to make few changes to [application.properties](https://github.com/pekka-siltanen/vttopenva/blob/master/application.properties) used by OpenVA. You can connect to the running openvaplusr-container by `docker exec -it openvaplusr bash` and edit it: `vi /application.properties`. If you do not like to use vi-editor, you may edit application.propertis using any text editor and copy the file to the running openvaplusr-container by `docker cp application.properties openvaplusr:/application.properties`.  After editing you need to restart the service: `docker-compose restart`.

In order to run VTT OpenVA on server you will have to replace line `server.url=http://localhost` with `server.url=http://<your ip or domain name>`. If you want to run OpenVA over secure https connection, you will need to generate certificate in p12-format and copy it to openvaplusr-container (`docker cp keystore.p12 openvaplusr:/keystore.p12`) and remove comments and edit lines `#server.ssl.key-store-password: <password>`
`#server.ssl.keyStoreType: PKCS12`
`#server.ssl.keyAlias: tomcat`
`#server.ssl.key-store: file:keystore.p12` in application.properties.