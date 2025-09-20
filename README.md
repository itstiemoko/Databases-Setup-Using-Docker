# Setup some databases using Docker / Docker Compose

This project provides a `compose.yml` file to quickly set up some databases for development or testing.

## Services

## Usage

1. **Clone this repository**

2. **Start the services :**
    ```sh
    docker compose up -d
    ```
    - up → starts the services
    - -d → detached mode (runs in background)

3. **Check running containers :**
    ```sh
     docker ps
    ```

4. **Check logs :**
    ```sh
     docker logs -f <container_name>
    ```

5. **Access the databases outside the container :**
    - MySQL: ```mysql -h <hostname_or_ip> -P <port> -u <username> -p```
        - -h → hostname or IP of the server (127.0.0.1, localhost, or container name in Docker networks).
        - -P → port number (default: 3306).
        - -u → username.
        
    - PostgreSQL: ```psql -h <hostname_or_ip> -p <port> -U <username> -d <database>```
        - -h → hostname or IP of the server (127.0.0.1, localhost, or container name in Docker networks).
        - -p → port number (default: 5432).
        - -U → username.
        - -d → database name.

6. **Access the databases inside the container :**
    - Connect inside container first : ```docker exec -it <container_name>```

    - Or directly 👇

    - MySQL:
        ```sh
        docker exec -it <container_name> mysql -u <username> -p
        ```
    - PostgreSQL:
        ```sh
        docker exec -it <container_name> psql -U <username> -d <database>
        ```

7. **Common Queries**

    - **MySQL:**
        ```sql
        -- Show all databases
        SHOW DATABASES;

        -- Show all tables in the current database
        SHOW TABLES;

        -- Describe a table
        DESCRIBE <table_name>;
        ```

    - **PostgreSQL:**
        ```sql
        -- Explore the database

            -- List all databases
            \l

            -- Connect to a database
            \c <database_name>

            -- List all tables in the current schema
            \dt

            -- Describe a table
            \d <table_name>

            -- List all schemas
            \dn

            -- Show current user and database
            \conninfo

        -- Inspect table details
            -- Describe a table (columns, types, etc.)
            \d tablename

            -- Get first 10 rows
            SELECT * FROM tablename LIMIT 10;

            -- Count rows
            SELECT COUNT(*) FROM tablename;
        ```

## Environment Variables

You can customize credentials in the `compose.yml` file.

## Stopping Services

```sh
docker compose down
```

## Notes

- Data is stored in named volumes for persistence.
- Change default passwords before using in production.
