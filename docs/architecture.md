\# Architecture



\## Tiers



Our stack has two tiers, each in its own container, started together by `compose.yaml`:



\- \*\*App tier:\*\* the service `app`, our Movie Ratings app (FastAPI), built from our `Dockerfile`.

\- \*\*Data tier:\*\* the service `db`, a Postgres 17 database that stores the movie ratings.



We have no proxy, so there is no third tier.



\## Who talks to whom



\- \*\*Browser → app:\*\* the browser opens http://localhost:8080. Compose forwards port 8080 on the laptop to port 8000 in the `app` container, where uvicorn listens. Only `app` publishes a port.

\- \*\*app → db:\*\* the app reaches the database at `db:5432`, using the service name `db` as the host (set in `DATABASE\_URL`). The database publishes no port, so only the app can reach it, inside Compose's network.

\- \*\*db → volume:\*\* Postgres keeps its data in the named volume `db-data` (`/var/lib/postgresql/data`), outside the container. That is why the entries survive `docker compose down` and `up`.

\- \*\*.env → app and db:\*\* both get the database password from `.env`, which is never committed. `.env.example` shows which value to set.



\## Sketch



!\[Architecture sketch: browser, app, db, volume and .env](architecture.jpg)



