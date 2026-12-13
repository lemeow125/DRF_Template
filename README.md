## DRF-Template

![Build Status](https://woodpecker.06222001.xyz/api/badges/2/status.svg)
![Demo Page Status](https://stats.06222001.xyz/api/badge/119/status)

A barebones Django REST Framework template for personal use in projects.

- Pre-templated emails
- Caching via Redis
- Debug mode profiling (via Django Silk)
- Template CI/CD for automated builds/tests/linting/deployments (see [service_queue](https://github.com/lemeow125/Service_Queue) for more info)

A live API demo can be found [here](https://api.template.06222001.xyz/api/v1/swagger)

### Development

- Create a copy of the `.env.sample` file and name it as `.env` in the same directory
- Populate `.env` with values
- Set `VERSION=local-dev` in `.env` so the locally built image is tagged separately from the registry image
- Run `docker compose --profile dev watch`

`docker compose watch` builds the image locally as `:local-dev`, starts Redis and Inbucket, and syncs `./src` into the container for hot-reloading (`.venv/` and `__pycache__/` are excluded). Hot-reloading only happens under `watch` — a plain `docker compose up` runs the image without syncing anything. This requires `DEBUG` to be set to `True`.

### Deployment

A sample `docker-compose.yml` is provided which I use in hosting the demo. `DEBUG` should be set to `False` when deploying as to not expose the Django Silk Profiler. Inbucket sits behind the `dev` Compose profile and is therefore never started in production, so make sure to specify an external SMTP server to process emails properly.

The Woodpecker deploy step builds and pushes the image tagged with the commit SHA, then on the host runs `docker compose pull` before `docker compose down` and `docker compose up -d --no-build`. The `--no-build` is required because the `django` service also declares a `build:` context — without it, a missing local image would be built on the host instead of pulled from the registry.

### URLs

- [Django Admin Panel](http://localhost:8000/api/v1/admin)
- [OpenAPI Swagger](http://localhost:8000/api/v1/swagger) (For documenting endpoints)
- [Inbucket](http://localhost:8025) (For email testing, `dev` profile only)
- [Django Silk](http://localhost:8000/api/v1/silk) (For performance profiling)
