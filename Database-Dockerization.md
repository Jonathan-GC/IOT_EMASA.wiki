Software Version: 1.0 | Date: 21 apr 2025

The purpose of this Installation and Deployment Guide is to describe in technical terms the steps necessary to install the software referred to ChirpStack open-source LoRaWAN Network Server and make it operational.

## Contents

[System Configurations](#system-configurations)

[Roles, Features, and Packages](#roles-features-and-packages)

[Command-Line](#command-line)

[Configured Values](#configured-values)

[Container Configurations](#container-configurations)

[Service 1 (Database)](#service-1-database)

[Roles, Features, and Packages](#roles-features-and-packages)

[Container Configuration](#container-configuration)

[Configured Values](#configured-values)

[Software Deployment](#software-deployment)

[Connection with EMASA API-REST](#connection-with-emasa-api-rest)

[Orchestration](#orchestration)

[Testing the Deployment](#testing-the-deployment)


# System Configurations

Installation of this product is supported on the following operation systems and versions:

* Linux Ubuntu 20.04
* Linux Ubuntu 22.04(recommended)
* Linux Ubuntu 24.04

## Roles, Features, and Packages

**Features**

The main software is fetched from the project’s repository on GitHub and stored on chirpstack-docker directory

**Packages**

The following software packages must be installed before the deployment of the software:

1. Git Version Control System
2. Curl Command-Line Requests Tool
3. Vim Command-Line Text Editor
4. Docker Engine

## Command-Line

**Authentication**

Most of the commands are recommended to be executed with administrative privileges

## Configured Values

The table below describes the values for your installation environment for future reference. (Note: recording of information throughout should be in keeping with your local policies for system documentation and password security). The following map describes the key, values used for the current system.

| Information | Value |
| --- | --- |
| Default User | dragino |
| Default Root User Password | dragino |
| Default Software Directory | /home/dragino/IOT_EMASA/persistance |

# Container Configurations

## Service 1 (Database)

The installation of this product is supported on the following operative systems and versions:

* Linux Ubuntu 20.04
* Linux Ubuntu 22.04(recommended)
* Linux Ubuntu 24.04

###  Roles, Features, and Packages

**Packages**

The following software packages must be installed on the construction of the Docker container:

1. postgresql: 16-alpine

###  Container Configuration

**Postgres Service Configuration:**

**Authentication**

Need to provide [postgres user, database name and password↗](#313-configured-values)

### Configured Values

The table below describes the values for your installation environment for future reference. (Note: recording of information throughout should be in keeping with your local policies for system documentation and password security). The following map describes the key, values used for the current deployment.

| Information | Value |
| --- | --- |
| Container name | postgres-1 |
| Postgres Default Server Administrator account name | chirpstack |
| Postgres Default Server Administrator account password | chirpstack |
| Postgres Default Database | chirpstack |
| Volumes | ● ./configuration/postgresql/initdb:/docker-entrypoint-initdb.d <br> ● postgresqldata:/var/lib/postgresql/data |
| Environment Variables | ● POSTGRES\_USER <br> ● POSTGRES\_PASSWORD <br>● POSTGRES\_DB |

# Software Deployment

## Connection with EMASA API-REST

To have communication with the EMASA middleware, it is necessary to add a network into docker system, to do it, run the following command

```sh
docker network -d bridge chirp-django-net
```
l
Then, add the netwroks prop into each container settings
```yml
networks:
    - chirp-django-net
```
## Orchestration

Modify/create a docker-compose.yaml file and copy the following code into it.

NOTE: Environment variables and ports can be changed as necessary
```yml
services:
    postgres:
        image: postgres:16-alpine
        restart: unless-stopped
        volumes:
        - ./configuration/postgresql/initdb:/docker-entrypoint-initdb.d
        - postgresqldata:/var/lib/postgresql/data
        environment:
        - POSTGRES_USER=chirpstack
        - POSTGRES_PASSWORD=chirpstack
        - POSTGRES_DB=chirpstack
        networks:
        - chirp-django-net
    
volumes:
    postgresqldata:

networks:
    chirp-django-net:
        external: true
```

Finally, open the terminal in the path where docker-compose.yaml file is located and insert the following command, then press enter.

```sh
docker-compose up --build -d
```
## Deployment Diagram for Database
![Diagram](https://github.com/Jonathan-GC/IOT_EMASA/blob/main/Documentation/Dockerization/resources/SVG/datebase_docker_diagram.svg)


# Testing the Deployment

Once the deployment is complete, it is possible to check if it was correctly set up by validating the owner of the Postgres database tables. In order to accomplish this, follow the guide below

1. Check if you can access the chirpstack database with the user chirpstack using the command

    ```sh
    docker exec -it <docker container name> \
    psql -U chirpstack -d chirpstack
    ```
12. Inside of the postgres interface run the command

    ```sh
    \l
    ```

3. A list of the available databases list is going to be displayed, make sure the owner is set to chirpstack.

    ```sh
    |Name        | Owner      | Encoding |
    |------------+------------+----------|
    |chirpstack  | chirpstack | UTF8     |
    |postgres    | chirpstack | UTF8     |
    |template0   | chirpstack | UTF8     |
    |template1   | chirpstack | UTF8     |
    ```
