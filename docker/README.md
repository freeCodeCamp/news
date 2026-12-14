## Notes

This directory contains the Dockerfile to build out the image for the publications from the eleventy output. Additionally, there are other files that can be used for testing and experimentation.

**What's in this directory:**

- The [`ghost`](./ghost) directory contains the docker-compose file and seed content for standing up a set of local Ghost instances. This is useful for local development and testing against a cluster of Ghost instances.
- The [`test/dev`](./test/dev) directory contains the docker-compose file to stand up a prod-like news instances that serves the `dist/` output of a previous `pnpm run build`.
- The [`test/prd`](./test/prd) directory contains the docker-compose file to stand up a prod-like news instances that pulls down the image from the registry and serves it up. This should be the closest to the production environment.

## Instructions

### For the `ghost` directory

- `docker compose up -d` to start the ghost instances.

### For the `dev` directory

- Copy `sample.env` to `.env` in the root of the project and fill in the values.
- Run `pnpm run build`. It writes `docker/languages/english/serve.json` and the `dist/` output that the image needs.
- Run `docker compose up -d` to stand up the prod-like development instance of `/news`.
- Visit `http://localhost/news` to see the site.

### For the `prd` directory

- Build and push the image to the registry, using the pipeline.
- Authenticate to the docker registry (`doctl registry login`)
- Pull the image from the registry (`docker pull registry.digitalocean.com/registry-name/image-name:latest`)
- Copy the sample file with `cp .env.sample .env` in the `prd` directory. Set `REGISTRY_NAME` and `IMAGE_NAME` in it. The stack uses the image `registry.digitalocean.com/<REGISTRY_NAME>/<IMAGE_NAME>:latest`.
- Run `docker compose up -d` to stand up the prod-like instance of `/news`.
- Visit `http://localhost/news` to see the site.
