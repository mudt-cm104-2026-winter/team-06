# Changelog

<!-- Every pull request adds one line at the top of "Unreleased":
- what changed, in one sentence (#<pull request number>)
Example:
- Entries can be deleted (#7)
-->

## Unreleased
- README shows the stage-2 image and how to run the app with its database (#54)
- The architecture sketch shows that .env gives the password to app and db (#56)
- Docs explain the services, where the data lives and where the passwords come from (#52)
- The app starts after the database and restarts if it crashes (#48)
- A fresh clone starts with copy .env.example .env, and Compose stops if the password is missing (#50)
- Entries are kept in Postgres and survive docker compose down and up (#45)
- Docs show the architecture of our stack with a sketch (#46)
- Docker skips files the image does not need (#42)
- Docs explain the container, README shows how to run it with Docker (#41)
- The app runs in a container, built from a Dockerfile (#40)
- Use of AI lists the last missing entries (#34)
- Use of AI lists everyone's entries with usernames (#32)
- CHANGELOG has no leftover conflict markers (#31)
- Movies can be searched by title (#21)
- Ratings can be deleted (#28)
- README explains the app, the team and how we work (#22)
- The page shows the number of ratings and the average (#27)
- Docs page on how we review pull requests (#16)
- Glossary with movie and app words (#26)
- Ratings are sorted, best first (#25)
- How-to-run shows the real clone address and a PowerShell tip (#24)
- Guide how to run the app on Mac and Windows (#20)
- Ratings must be between 1 and 5 (#17)
- New pull requests start with a template (#19)
- Movies can be rated with title, rating and person (#15)
- Start from the repository template

