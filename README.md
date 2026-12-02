# OpenStreetMap and PostGIS

**Student:** Sophia Rooney

**Course:** GIST 604B – Open Source GIS

**Module:** Module 5 - OSM & PostGIS Spatial Analysis

**University of Arizona**

## Project Description
In this project I loaded OpenStreetMap data into a PostGIS database in order to perform spatial analysis on the OSM data. Additionally, I explored the provided SQL queries and functions before adapting them for use in my area of interest. 

## Tools and Technologies
- OpenStreetMap
- Python
- PostGIS 

## What I Did
- Use Python to create a PostGIS database and import OSM data
- Write and test SQL queries
- Run SQL queries through a Jupyter notebook
- Inspect the results and modify as needed

## How to View / Run
Browse the files in this GitHub repository. The /src folder contains the Python workflow for setting up the OSM PostGIS workflow and importing data. The /sql folder contains all SQL queries written for this project. The /notebooks folder contains Python workflows for running SQL queries on the OSM data and visualizing the results. 

## Repository Structure  .
    ├── .devcontainer/
    │   ├── Dockerfile
    │   └── devcontainer.json
    ├── notebooks/
    │   ├── setup_osm_postgis.ipynb
    │   └── osm_postgis_queries.ipynb
    ├── sql/
    │   └── arizona/
    │       ├── 01_osm_restaurant_distribution.sql
    │       ├── 02_osm_park_area_by_county.sql
    │       ├── 03_osm_restaurants_near_streets.sql
    │       ├── 04_osm_railway_density_by_county.sql
    │       └── 05_osm_county_amenity_synthesis.sql
    ├── src/
    │   └── setup_osm_postgis.py
    ├── docker-compose.yml
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

- Notebooks are for exploration and learning.
- sql/arizona folder contains sql scripts discussed in the lectures.
- Data is downloaded and prepared inside the Codespace environment and is not stored in this repository.
- The database runs in a separate PostGIS container using Docker.
