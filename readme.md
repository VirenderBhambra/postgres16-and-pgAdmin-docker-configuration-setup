# PostgreSQL 16 & pgAdmin Docker Compose Setup

This repository provides a Docker Compose setup for running PostgreSQL 16 with pgAdmin, designed for easy database initialization and restoration.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Configuration](#configuration)
- [Database Initialization](#database-initialization)
- [Database Restoration](#database-restoration)
- [Accessing pgAdmin](#accessing-pgadmin)
- [Stopping the Services](#stopping-the-services)

## Features

- **PostgreSQL 16**: Latest stable version of PostgreSQL.
- **pgAdmin 4**: Web-based administration tool for PostgreSQL.
- **Automatic Database Initialization**: Easily initialize your database with SQL scripts on first run.
- **Database Restoration**: Facilitates restoring databases via pgAdmin.
<p align="center">
  <img src="docker-setup.png" alt="Docker Setup Diagram">
</p>

## Prerequisites

- Docker
- Docker Compose

## Setup

1.  Clone this repository:

    ```bash
    git clone https://github.com/VirenderBhambra/postgres16-and-pgAdmin-docker-configuration-setup.git
    cd postgres16-and-pgAdmin-docker-configuration-setup
    ```

2.  Create 2 `.env` files in the root directory based on the provided `env.example` (if any), and configure your environment variables.

3.  Start the services:
    ```bash
    docker-compose up -d
    ```

## Configuration

Adjust the environment variables in your `.env` files (or directly in `docker-compose.yml`) to suit your requirements. Key variables typically include:

- `POSTGRES_USER`: PostgreSQL superuser username.
- `POSTGRES_PASSWORD`: PostgreSQL superuser password.
- `POSTGRES_DB`: Default database name.
- `PGADMIN_DEFAULT_EMAIL`: Email for pgAdmin login.
- `PGADMIN_DEFAULT_PASSWORD`: Password for pgAdmin login.

## Database Initialization

To automatically initialize your PostgreSQL database with custom SQL scripts on the first run:

1.  Place your SQL dump files (e.g., `init.sql`) into the `pgbackup` directory before starting the Docker Compose services.
2.  The scripts in `pgbackup` will be executed when the PostgreSQL container starts for the first time.

## Database Restoration

To restore a database using pgAdmin:

1.  Place your SQL dump file (e.g., `backup.sql`) into the `pgadmin_storage` directory. This directory is mounted into the pgAdmin container, making the files accessible from within the pgAdmin web interface for restoration.
2.  Access pgAdmin (see [Accessing pgAdmin](#accessing-pgadmin)).
3.  Connect to your PostgreSQL server.
4.  Use pgAdmin's "Restore" functionality, navigating to the `/pgadmin_storage` path within the pgAdmin file browser to select your dump file.

## Accessing pgAdmin

Once the services are running, you can access pgAdmin via your web browser:

- **URL**: `http://localhost:5050` (or the port you configured)
- **Email**: `PGADMIN_DEFAULT_EMAIL` (from your `.env` file)
- **Password**: `PGADMIN_DEFAULT_PASSWORD` (from your `.env` file)

## Stopping the Services

To stop and remove the containers, networks, and volumes:

```bash
docker-compose down -v
```
