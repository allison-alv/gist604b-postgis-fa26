# Assignment 4: PostGIS Database Orchestration

**Student:** Allison Alvarado  
**Course:** GIST 604B – Open Source GIS  
**Module:** Module 4 – PostGIS Database Orchestration  
**University of Arizona**

## Project Description
This project sets up a containerized PostgreSQL/PostGIS spatial database environment in GitHub Codespaces to store, query, and analyze vector geospatial datasets. It covers importing New York City workshop layers—neighborhoods, census blocks, streets, and subway stations—into PostGIS and writing SQL queries covering basic queries, geometries, spatial relationships, and spatial joins alongside lecture demo scripts.

## Tools and Technologies
- PostgreSQL / PostGIS (`postgis/postgis:15-3.3`)
- Docker & Docker Compose (Docker-in-Docker in GitHub Codespaces)
- SQL (`shp2pgsql`, `psql`, basic SQL, geometry queries, spatial relationships, and spatial joins)
- VS Code PostgreSQL extension / PostgreSQL Explorer

## What I Did
- Forked the `gist604b-postgis-fa26` GitHub repository and launched a development environment in GitHub Codespaces.
- Started a separate PostgreSQL/PostGIS container (`postgis/postgis:15-3.3` on port `5432`), connected VS Code PostgreSQL Explorer, created the `nyc` database, and enabled the PostGIS extension.
- Downloaded `postgis-workshop-2020.zip` into `data/nyc/` inside the Codespace environment and extracted the shapefiles.
- Imported `nyc_neighborhoods`, `nyc_census_blocks`, `nyc_streets`, and `nyc_subway_stations` (SRID `26918` / UTM Zone 18N) into the `nyc` database using `shp2pgsql` and `psql`.
- Reviewed the lecture demo SQL scripts in `demos/` and completed the exercises in `sql/01_basic_sql_queries.sql`, `sql/02_geometry_queries.sql`, `sql/03_spatial_relationships.sql`, and `sql/04_spatial_joins.sql`.

## How to View / Run
- **Start the PostGIS container:** Open the terminal in GitHub Codespaces and run `docker compose up -d` (verify with `docker ps`).
- **Load NYC shapefiles:** Create `data/nyc/`, download and unzip `postgis-workshop-2020.zip` inside the Codespace environment, and run `shp2pgsql -s 26918 <shapefile> <table_name> | psql -h localhost -U postgres -d nyc`.
- **Run SQL queries:** Open the exercise files in `sql/` (or reference scripts in `demos/`), select the `nyc` database connection in the VS Code PostgreSQL extension, highlight the SQL statements, right-click, and select **Run Query**.

## Repository Structure

    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   └── Dockerfile
    ├── sql/
    │   ├── 01_basic_sql_queries.sql
    │   ├── 02_geometry_queries.sql
    │   ├── 03_spatial_relationships.sql
    │   └── 04_spatial_joins.sql
    ├── demos/
    │   ├── demo_aggregation_queries.sql
    │   ├── demo_basic_queries.sql
    │   ├── demo_filtering_queries.sql
    │   └── demo_postgis_queries.sql
    └── docker-compose.yml

