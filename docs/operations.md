# Operations

## Which services, and what each is for

Our stack has two services, defined in `compose.yaml` and started together with `docker compose up -d`:

- **`app`**: our Movie Ratings app (FastAPI and uvicorn), built from our `Dockerfile`. It is the only service with a published port: the browser opens http://localhost:8080, which goes to port 8000 in the container.
- **`db`**: a Postgres 17 database (official image `postgres:17-alpine`) that stores the movie ratings. It publishes no port; only `app` reaches it, at `db:5432`.

`db` starts before `app` (`depends_on`). If `app` crashes because the database is not ready yet, Docker starts it again (`restart: on-failure`).

## Where the data lives, and why it survives down and up

Postgres keeps its data in `/var/lib/postgresql/data` inside the `db` container. That folder is a named volume, `db-data`, which lives outside the container. `docker compose down` removes the containers, but not the volume, so after `docker compose up -d` all entries are still there.

Only `docker compose down -v` deletes the volume, and with it all entries. We use it only to clean up after practising.

## Where the passwords come from

The database password is never written in `compose.yaml` or anywhere else in Git. `compose.yaml` reads it as `${POSTGRES_PASSWORD}` from the file `.env` next to it. `.env` is in `.gitignore` and `.dockerignore`, so it is never committed and never ends up in our image on Docker Hub.

A fresh clone starts with `copy .env.example .env` (Mac/Linux: `cp`): `.env.example` has the same name with a placeholder value. If `.env` is missing, Compose stops with "set it in .env, see .env.example".

Postgres sets the password only when its volume is empty. Changing `.env` later gives "password authentication failed"; a fresh clone in a new folder gets a new, empty volume.