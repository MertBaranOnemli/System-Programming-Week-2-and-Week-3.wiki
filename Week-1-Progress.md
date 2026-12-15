**Goal:** repository, accounts, environment, plan, skeletons.

## Done
- GitHub and Docker Hub accounts created with school e-mail
- Repository created; work done on `feature/*` branches and merged through pull requests
- Plan for Weeks 1–3 (tasks tracked as issues / project board)
- README.md, LICENSE (MIT), .gitignore, PR template with self-review checklist, issue template
- Skeletons: `scripts/start.sh`, `scripts/stop.sh` (strict mode + trap), `Dockerfile`, minimal C++ `main.cpp` + CMake
- Development environment verified: Docker, g++, CMake, libpqxx, shellcheck

## Decisions
- Ubuntu 24.04 base image (libpqxx 7.8 available as a package)
- C++17 (required by libpqxx 7)
- CMake instead of Makefile (pkg-config integration for libpqxx)

## Problems / notes
- (write your own: e.g. "had to add my user to the docker group")

## Next week
- PostgreSQL container, app Dockerfile, network, volume, pg_isready, start/stop/status, first Docker Hub push
