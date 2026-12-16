# Movie Ratings

## What this is

Movie Ratings is a small web app for our study group. You enter a movie title, a rating from 1 to 5 and your name, and the app shows all ratings in a table. You can search movies by title.

## How to run it

### With Docker Compose

    copy .env.example .env
    docker compose up -d

Then open http://localhost:8080. On Mac/Linux use `cp` instead of `copy`. Stop it with `docker compose down` (the entries stay).

### With the image from Docker Hub

Our image is `ahmtekn0/team-06:stage-2` (for Apple Silicon and Intel/AMD). The app needs the database, so start it with Compose instead of `docker run`:

```bash
docker compose pull app
docker compose up -d --no-build
```

Or build the image yourself from this repo: `docker compose up -d --build`.

Why the app runs in a container and what each Dockerfile line does: [docs/container.md](docs/container.md)

### Without Docker

You need Python 3.10 or newer and a Postgres database. The easiest way to get one is a Postgres container:

```bash
docker run -d --name things-db -e POSTGRES_DB=things -e POSTGRES_USER=things -e POSTGRES_PASSWORD=change-me -p 5432:5432 postgres:17-alpine
```

Then start the app:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DATABASE_URL=postgresql://things:change-me@localhost:5432/things   # Windows PowerShell: $env:DATABASE_URL="postgresql://things:change-me@localhost:5432/things"
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`, and the database with `docker rm -f things-db`.

More details for Mac and Windows: [docs/how-to-run.md](docs/how-to-run.md)

## Team

| GitHub | Role |
|---|---|
| v-johns | Protecting `main` (ruleset, pull request template), movie fields, search, README |
| azra-sarac | Reviews, rating check 1–5, sorting, docs: how to run, glossary |
| ahmtekn0 | Board and issues, delete, count and average, docs: how we review |

## How we work

- Every piece of work starts as an issue on our board (Todo, In Progress, Done). Issues belong to one of three epics: Movies, Overview, Docs.
- One branch per issue, named after it, for example `9-search-by-title`.
- Nobody commits directly to `main`. A ruleset requires a pull request with one approval.
- Every pull request uses our template (What, Why, How to check) and closes its issue with `closes #n`.
- Another team member reviews with at least one comment on a line. If something must be fixed, they choose "Request changes".
- After the approval, the author merges with "Create a merge commit".
- Every pull request adds one line to the top of `CHANGELOG.md`, with the pull request number.
- Conflicts are solved on the laptop: merge `main` into the branch, fix, commit, push.

## Sources
- 2026-11-09: Course sheet "Team Project and Assessment 1" (v-johns), used for the checklist and our plan
- 2026-11-09: Expert sheet C "Protect main" (v-johns), used to set up the ruleset and the pull request template
- 2026-12-11: Course file `storage-postgres/storage.py` (azra-sarac), used as `app/storage.py` without changes
- 2026-12-11: Expert sheet A "Data and a Named Volume" (azra-sarac), used for `compose.yaml` and the named volume
- 2026-12-12: Expert sheet B "Configuration, .env and .env.example" (v-johns), used for .env.example, the required password and the Compose section
## Use of AI

- 2026-11-09: Claude Code (ahmtekn0), used to plan epics and issues and to create issues #4-#14 from our plan, checked on GitHub
- 2026-11-09: Claude (v-johns), used to plan the work from the assignment, checked against the course sheets
- 2026-11-12: Claude Code (ahmtekn0), used to draft my review and approval on PR #15, checked by reading the diff myself
- 2026-11-12: Claude Code (ahmtekn0), used to help write docs/how-we-review.md (PR #16), checked by reading every section
- 2026-11-12: Claude (v-johns), used to explain the field changes for #4 and the Git steps, checked with `git show` and the review
- 2026-11-15: Claude (azra-sarac), used to explain Git steps and for drafts of docs/how-to-run.md, docs/glossary.md and the sorting line in main.py, checked by reading every line, comparing with the README and testing the commands myself
- 2026-11-15: Claude (v-johns), used to explain the search filter (#9) and to draft the README sections (#10), checked line by line with `git diff`
- 2026-11-16: Claude Code (ahmtekn0), used to add the review order and solve the CHANGELOG merge conflict in PR #16, checked by reading the final files
- 2026-11-16: Claude Code (ahmtekn0), used to write and test the count and average feature in PR #27, checked by running the app with different ratings
- 2026-11-16: Claude Code (ahmtekn0), used to test PR #21 and draft my reviews on #21 and #22, checked by reading the comments
- 2026-11-16: Claude Code (ahmtekn0), used to solve CHANGELOG conflicts in #16 and #27 and merge them, checked by running the app
- 2026-11-16: Claude (v-johns), used to prepare my reviews of other pull requests, checked by reading the changes myself in "Files changed"
- 2026-11-17: Claude Code (ahmtekn0), used to write and test the delete feature in PR #28, checked by running the app and reading every line
- 2026-11-17: Claude Code (ahmtekn0), used to answer the review on PR #28, solve its CHANGELOG conflict and merge it, checked by running the app
- 2026-11-17: Claude Code (ahmtekn0), used to test PR #21 together with the latest main and draft my approval, checked by running the app
- 2026-11-17: Claude Code (ahmtekn0), used to find and remove the leftover conflict markers in CHANGELOG (PR #31) and add a check to how-we-review, checked by searching the file
- 2026-11-17: Claude (v-johns), used to resolve the merge conflicts in main.py and CHANGELOG.md for #9 and #10 and to fill in this section, checked with `git diff` and by reading the final files
- 2026-11-17: Claude Code (ahmtekn0), used to review PR #32 and write the one-click suggestions, checked by reading the final README and CHANGELOG
- 2026-11-17: Claude Code (ahmtekn0), used to close the epics, check every item of the checklist and set the tag stage-1, checked on github.com
- 2026-11-17: Claude Code (ahmtekn0), used to add these missing entries (PR #34) and move the tag stage-1 to the new main, checked on github.com
- 2026-12-04: Claude (azra-sarac), used for step-by-step guidance and a first version of the Dockerfile, checked by building the image and opening the page on port 8080
- 2026-12-08: Claude Code (ahmtekn0), used to build the image for amd64 and arm64 and push it as ahmtekn0/team-06:v1, checked by pulling it from Docker Hub and running both versions
- 2026-12-09: Claude Code (ahmtekn0), used to review PR #41, write the line comments and add .dockerignore (#42), checked by reading the rendered docs on GitHub and building the image myself
- 2026-12-08: Claude (v-johns), used to explain the Dockerfile, draft docs/container.md and the Docker part of "How to run it" (#39), checked by reading every line and running the docker run command from the README myself. 
- 2026-12-11: Claude (azra-sarac), used for step-by-step guidance on storage.py, compose.yaml and the Git and Docker commands in PR #45, checked by running the app, adding a movie, `docker compose down` and `up -d`
- 2026-12-11: Claude Code (ahmtekn0), used to test PR #45 with docker compose and write the review, checked by adding movies and running docker compose down and up
- 2026-12-11: Claude Code (ahmtekn0), used to add depends_on and restart to compose.yaml (#47), checked by stopping the db, starting it again and watching the start order in docker compose up
- 2026-12-12: Claude (v-johns), used for step-by-step guidance on .env.example, the required password in compose.yaml and the Compose section of the README (#49), checked with docker compose config, by renaming .env to see the error, and by running the stack
- 2026-12-12: Claude Code (ahmtekn0), used to update How to run it for the stage-2 image (#54), build the multi-arch image ahmtekn0/team-06:stage-2 and push it, checked by running the Python way against a Postgres container and pulling the image with docker compose pull
