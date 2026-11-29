![Image](/docs/images/general/athenlyx-high-resolution-logo_banner.png)

# Welcome to AthenlyX.com Github

[![Build Check](https://github.com/PhilT95/athenlyx/actions/workflows/build.yml/badge.svg)](https://github.com/PhilT95/athenlyx/actions/workflows/build.yml)
[![Security Check](https://github.com/PhilT95/athenlyx/actions/workflows/security.yml/badge.svg)](https://github.com/PhilT95/athenlyx/actions/workflows/security.yml)
[![Vale Linter](https://github.com/PhilT95/athenlyx/actions/workflows/vale.yml/badge.svg)](https://github.com/PhilT95/athenlyx/actions/workflows/vale.yml)

This is the git repository the website [AthenlyX.com](https://athenlyx.com) is build from using [Zensical](https://zensical.org/). If you want to use this repository as a base for your documentation, please make sure you adapt and change all domain-specific values and don't forget to change the documents with yours!


Since this project mostly contains markdown documents that are compiled to webpages using MkDocs, there are no vulnerabilities affecting this project at this time. Vulnerabilities related to used services and products that this project is based on are not listed here.


If you want to find out about how the Website is hosted and the infrastructure behind it, please refer to the website itself. (Way easier to navigate)

## Repository layout

| Path | Content |
|---|---|
| `docs/` | The pages of the website |
| `theme/` | Theme overrides (`theme/overrides/`) and snippets appended to every page (`theme/includes/`) |
| `docker/` | The container setup: the content API (`api/`), the updater (`updater/`), the nginx configuration of the `web` container (`web/`) and an example for the host nginx (`host/`) |
| `scripts/` | Helper scripts for the build and for manual update requests |
| `.config/` | Vale and cSpell configuration |
| `.github/` | CI/CD workflows, issue templates and the [contribution workflow](.github/CONTRIBUTING.md) |
| `zensical.toml` | Site configuration and navigation |
| `Dockerfile`, `compose.yaml`, `.env.example` | Docker images and services. They stay in the root, because the updater and `docker compose` expect them there. |

## Local preview

You need **Python** 3.10 or later and **pip**.

```sh
pip install -r requirements.txt
zensical serve
```

This installs Zensical in the version used by CI and by the Docker build. Zensical bundles all its dependencies, so no additional packages are needed.

| Command | Description |
|---------|-------------|
| `zensical serve` | Start local preview server at `localhost:8000` |
| `zensical build` | Build static site to `site/` directory |
| `zensical build --strict` | Build with strict mode (fails on warnings) |

The SEO post-processing step (`scripts/ultralytics.py`) needs `mkdocs-ultralytics-plugin`. It only runs in the Docker build, so you do not need it for local work.

## Deployment

The website runs in Docker. After a merge to `main` the server builds and deploys the new version by itself and rolls back if it does not start.

| Requirement | Purpose |
|-------------|---------|
| Docker Engine and the Compose plugin | Run the containers |
| A host nginx (or any reverse proxy) | TLS and routing to the local ports |

```sh
cp .env.example .env      # set UPDATE_SECRET, REPO_URL and the ports
docker compose up -d --build
```

See [Zensical in Docker with automatic updates](docs/services/zensical/zensical_docker_deployment.md) for the setup, and the technical documentation of the parts:

- [`docker/updater/`](docker/updater/README.md): the service that performs the updates
- [`docker/api/`](docker/api/README.md): the content API for bots and AI agents
- [`.github/workflows/`](.github/workflows/README.md): the CI/CD pipeline and GitHub settings

## CI/CD

GitHub Actions runs these checks on every push and pull request:

| Workflow | Check |
|----------|-------|
| `build.yml` | `zensical build --strict` |
| `vale.yml` | Prose linting of `docs/` |
| `security.yml` | Secret scanning with Gitleaks |
| `docker.yml` | The images build and start, and the updater tests pass |
| `preflight.yml` | Pull requests only: changelog and navigation are updated |

A push to `main` runs `deploy.yml`, which asks the updater on the server to deploy the new version.

