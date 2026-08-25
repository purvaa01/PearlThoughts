# Gitea Local Setup

## Description

Gitea is a self-hosted Git service providing Git repository hosting, code review, collaboration, package registry, and CI/CD capabilities.

This setup demonstrates how to build and run Gitea locally from source without Docker using WSL.

## Environment

- Architecture: x86_64
- Go: 1.27.0
- Node.js: 22.22.1
- npm: 9.2.0
- pnpm: 11.22.0
- Make: 4.4.1
- Git: 2.53.0


## Steps Completed

1. Cloned the official Gitea repository.
2. Reviewed the project documentation and repository structure.
3. Set up the required Go, Node.js, pnpm, Make, and Git environment.
4. Installed frontend dependencies using `pnpm install`.
5. Built Gitea from source using `make build`.
6. Verified the generated Gitea binary.
7. Started Gitea locally without Docker.
8. Configured SQLite3 for the local database.
9. Completed the initial Gitea setup and logged in successfully.

## Run Gitea Locally

From the Gitea project directory:

```bash
./gitea web
```

Gitea is configured to listen on port 3001.

Access it from a browser:
```
http://localhost:3000
```

## Build

To build Gitea from source:
``` 
make build
```


To verify the build:
``` 
./gitea -v
```
