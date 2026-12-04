\# Container



\## Why does the app run in a container at all?



To run Movie Ratings without Docker, you need the right Python version, a virtual environment, and FastAPI, uvicorn and Jinja2 installed. Every laptop in our team is set up a bit differently, so the app can work on one laptop and break on another, even with exactly the same code from GitHub. A container solves this: the image packs our app together with Python and all its dependencies, already installed. Anyone with Docker can start it with one command, and it runs the same way on every laptop. This also makes the next step easier, because the app and the database can later be started together instead of everyone installing them by hand.



\## Which base image, and why that one?



We use `python:3.12-slim`. It is the official Python image, so Python is already installed and we only have to add our own packages. We chose the `slim` variant because it contains only what is needed to run Python, which makes the image much smaller and faster to download than the full image. We pinned the version to 3.12 instead of using `latest`, so every build uses the same Python version. With `latest`, the image could change without us noticing and suddenly break the app. Our app needs Python 3.10 or newer, so 3.12 fits.



\## What does each step in the Dockerfile achieve?



`FROM python:3.12-slim` is the starting point: a small Linux system with Python already installed.



`WORKDIR /code` creates the folder `/code` inside the container and makes it the working folder, so all following steps happen there.



`COPY requirements.txt .` copies only the list of packages into the container first.



`RUN pip install --no-cache-dir -r requirements.txt` installs those packages (FastAPI, uvicorn, Jinja2). We copy and install the requirements before the code on purpose: Docker saves every step as a layer and reuses it if nothing changed. When we only change our code, the packages do not have to be installed again, so the build is much faster. `--no-cache-dir` stops pip from keeping its download files, which keeps the image smaller.



`COPY app ./app` copies our actual application code into the container.



`EXPOSE 8000` documents that the app listens on port 8000. It does not open the port by itself; that happens with `-p 8080:8000` when we start the container.



`CMD \[...]` is the command that runs when the container starts: uvicorn serves our app. `--host 0.0.0.0` is important: it makes the app accept connections from outside the container. With the default `127.0.0.1`, the app would only be reachable from inside the container and our browser could not open the page.

