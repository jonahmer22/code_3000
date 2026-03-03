# Security

## Intended users
- This repository is intended for me to store, submit and showcase my work for my CSE3000 course.
- This repository is not intended to be deployed as a production service or used by the general public.

## Security risk / threat assessment
This repo contains course code and related project files. The primary risks if it fell into the wrong hands would be:
- **Academic integrity:** someone could copy work or solutions.
- **Misuse of scripts:** if there are scripts that read/write files, make network requests, or run system commands, they could be misused if blindly executed.

## Steps taken to secure the repository (or why not necessary)
Because this is a class repository and not a production system, security controls are really not necessary. Realistically there is no code in this repo that anyone but me and and autograder will run so it is not required to take security practices.

Some basic security precautions that have been taken:
- **No secrets in the repo:** credentials like API keys (there aren't any) are not committed.\
- **`CODEOWNERS` file:** a basic `CODEOWNERS` file designates people that have created files or edited code.
- **`.gitignore` hygiene:** local config files, build artifacts, and environment files like `env` and metadata `.DS_Store` are ignored.