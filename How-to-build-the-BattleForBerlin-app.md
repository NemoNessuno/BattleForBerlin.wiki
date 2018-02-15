# How to
This page shall give any interested reader a rough overview on how we ended up with the project you find in this repository as well as a reminder to us, the authors, so that we can refresh our memories on the topics touched in the course "Geospatial Databases" if the need arises.

The setup of the BattleForBerlin app consists of (the usual) three parts of a database centered application:
  1. The database itself. In this case a [PostgreSQL](https://www.postgresql.org/) database with [PostGIS](http://postgis.net/) extensions. We put it into a [docker](https://hub.docker.com/r/mdillon/postgis/) container to be able to get rid of it later on without causing too much hassle.
  2. A server to access, process and store the data. We went with [Flask](http://flask.pocoo.org/) and [GeoAlchemy 2](https://geoalchemy-2.readthedocs.io/en/latest/) in Python 2.7 (yeh yeh we know... feel free to pull it up to Python 3.). Check the requirements.txt in the src directory for additional dependencies.
  3. A reverse proxy located in `candidates_proxy`. Its purpose is to make the API of [abgeordnetenwatch.de](https://www.abgeordnetenwatch.de/) available to the browser. We extracted it into a dedicated app due to performance reasons. The main application uses a synchronous worker to avoid race conditions. The proxy uses the faster `gevent` worker instead.
  4. A UserInterface. In this case [Vue.js](https://v1.vuejs.org/) It will be discussed at the end of the document.

## Setup the database
We went with an unmodified [docker image](https://hub.docker.com/r/mdillon/postgis/) that contains an installation of PostgreSQL and the necessary PostGIS extensions. So setting it up was as simple as following the instructions on the [docker hub page](https://hub.docker.com/r/mdillon/postgis/). Which consisted of installing docker (if you don't know how to do that please follow the instructions [here](https://docs.docker.com/)) and then casome-postgislling: `docker run --name [your name] -e POSTGRES_PASSWORD=[password] -d mdillon/postgis`
for further instructions please refer to the given link. Afterwards you can either use the psql command or use [pgAdmin](https://hub.docker.com/r/dpage/pgadmin4/) to manage your database(s).

### Filling the database
**Please Note that we found a GitHub repository which contains a lot of voting data. You can find it [here](https://github.com/okfde/wahldaten) (It's mainly german though)**

We only concentration on the election held in 2017 so we will only give our steps for that year:
  1. Download the data from [daten.berlin.de](https://daten.berlin.de/datensaetze/geometrien-der-wahlbezirke-f%C3%BCr-die-bundestagswahl-berlin-2017)
  2. Import the shape data via. 
     `shp2pgsql -s 25833 -W "latin1" RBS_OD_UWB.shp [tablename] | psql -h localhost -U postgres -d [db_name]`
     **Please note that you have to do this either in interactive mode or via docker exec if you run PostGIS in docker like we did**
  3. We also split up the shapes into what we call urn

# Frontend

The frontend uses Vuejs and is build with webpack.
Webpack is a popular tool to build web applications. It comes with a development server, that automatically watches for file changes and informs the web browser about them. This makes it possible to edit styles and watch live how the Look-and-Feel of the website changes.
The development server can be started with
```bash
cd frontend
yarn dev # or npm run dev
```

It also comes with a minifier, that compresses the javascript and style files as much as possible.
The build process can be simply called by
```bash
yarn build
```

As map library we use [Leaflet](http://leafletjs.com/). It is able to understand [GeoJSON](https://tools.ietf.org/html/rfc7946).
The backend provides the GeoJSON that is enriched with election results. 
There are the voting districts *(Wahlkreise)* and the actual letter districts. 
As usually a letter district *(Briefwahlbezirk)* overlaps three ballot box districts *(Urnenwahlbezirk)* we decided to merge them. This makes a lot of things simpler, but we loose a bit of granularity.

Leaflet has the concept of layers (how suprising) - we added three layers
* Wahlkreise
* Wahlbezirke
* Animation
The animation layers purpose is to demonstrate how the gerrymandering algorithm in the backend works.
The backend is able to provide intermediate steps before it has actually finished its computation.
The frontend picks them up and shows every half second the next step. (Usually one computation takes about 4 to 5 seconds, outputting roughly 60-80 steps. So usually the frontend is still rendering after all steps have been downloaded to the frontend).

Literally everything that does not directly involve the map is implemented in a vue-ish way. 
The [Vue-Router](https://router.vuejs.org/) decides which component to show and most buttons are just router links, allowing the user to switch to a new component.

# Deployment setup

Everything is running behind a an nginx acting as a reverse proxy.
The frontend files (the output of `yarn build`) are directly placed in the webroot of the nginx.
The nginx proxies requests to the backend and the candidates proxy. (Yes, we know, we have a reverse proxy behind a proxy reverse proxy and could have been solved better).
Also, because we don't want everybody mess up with our server, where we show the project, we added some very basic authentication mechanism.
For every request, the nginx asks that authorization app, if the client is allowed to access that resource.
The authorization app knows just one user and asks for a password (might be extended with a real user management system, Flask-WTF perhaps?)