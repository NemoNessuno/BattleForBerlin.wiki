# How to
This page shall give any interested reader a rough overview on how we ended up with the project you find in this repository as well as a reminder to us, the authors, so that we can refresh our memories on the topics touched in the course "Geospatial Databases" if the need arises.

The setup of the BattleForBerlin app consists of (the usual) three parts of a database centered application:
  1. The database itself. In this case a [PostgreSQL](https://www.postgresql.org/) database with [PostGIS](http://postgis.net/) extensions. We put it into a [docker](https://hub.docker.com/r/mdillon/postgis/) container to be able to get rid of it later on without causing too much hassle.
  2. A server to access, process and store the data. We went with [Flask](http://flask.pocoo.org/) and [GeoAlchemy 2](https://geoalchemy-2.readthedocs.io/en/latest/) in Python 2.7 (yeh yeh we know... feel free to pull it up to Python 3.). Check the requirements.txt in the src directory for additional dependencies.
  3. A UserInterface. In this case [Vue.js](https://v1.vuejs.org/)

## Setup the database
We went with an unmodified [docker image](https://hub.docker.com/r/mdillon/postgis/) that contains an installation of PostgreSQL and the necessary PostGIS extensions. So setting it up was as simple as following the instructions on the [docker hub page](https://hub.docker.com/r/mdillon/postgis/). Which consisted of installing docker (if you don't know how to do that please follow the instructions [here](https://docs.docker.com/)) and then calling:
`docker run --name [your name] -e POSTGRES_PASSWORD=[password] -d mdillon/postgis`
for further instructions please refer to the given link.