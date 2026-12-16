# Snippetbox

A small web application for pasting and sharing text snippets, written in Go
using only the standard library's `net/http` and `html/template`, backed by
MySQL.

## Requirements

- Go 1.27+
- Docker and Docker Compose (for the MySQL database)

## Getting started

1. **Start the database**

   ```sh
   docker compose up -d
   ```

   This starts MySQL 8.4 on `localhost:3306`. On first start (empty data
   volume) the scripts in `db/init/` create the `snippets` table and seed it
   with a few example snippets. The `web` user is limited to
   `SELECT`, `INSERT`, `UPDATE` and `DELETE` on the `snippetbox` database.

   Credentials can be overridden with environment variables or a `.env` file:

   | Variable              | Default |
   | --------------------- | ------- |
   | `MYSQL_ROOT_PASSWORD` | `root`  |
   | `MYSQL_USER`          | `web`   |
   | `MYSQL_PASSWORD`      | `pass`  |

2. **Run the web server** from the project root (templates and static files
   are loaded from relative paths under `./ui`):

   ```sh
   go run ./cmd/web
   ```

3. Open <http://localhost:4000>.

### Command-line flags

| Flag    | Default                                | Description                |
| ------- | -------------------------------------- | -------------------------- |
| `-addr` | `:4000`                                | HTTP network address       |
| `-dsn`  | `web:pass@/snippetbox?parseTime=true`  | MySQL data source name     |

Example:

```sh
go run ./cmd/web -addr=":8080" -dsn="web:secret@tcp(localhost:3306)/snippetbox?parseTime=true"
```

## Routes

| Method | Path                    | Description                      |
| ------ | ----------------------- | -------------------------------- |
| GET    | `/`                     | Home page with the latest snippets |
| GET    | `/snippet/view?id={id}` | Show a single snippet            |
| POST   | `/snippet/create`       | Create a snippet (currently inserts a hard-coded example) |
| GET    | `/static/...`           | Static assets (CSS, JS, images)  |

## Project structure

```
cmd/web/            Application entry point, HTTP handlers, routes, helpers
internal/models/    Database models (SnippetModel: Insert, Get, Latest)
ui/html/            Go templates: base layout, partials, and pages
ui/static/          CSS, JavaScript and images
db/init/            Schema and seed SQL run on first database start
docker-compose.yml  Local MySQL service
```

## Resetting the database

The init scripts only run when the data volume is empty. To start from a clean
database:

```sh
docker compose down -v
docker compose up -d
```
