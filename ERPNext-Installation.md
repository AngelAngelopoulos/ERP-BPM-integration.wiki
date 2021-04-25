## Cloning the repository and preliminary steps

```
git clone https://github.com/frappe/frappe_docker.git
cd frappe_docker
```

The following installation is for single bench if you want to consult other forms of installation consult the [documentation](https://github.com/frappe/frappe_docker).

## Single bench

This setup starts traefik service as part of single docker-compose project. It is quick to get started locally or on production for a single server with single deployment.

This is not suitable when multiple services are installed on cluster with shared proxy/router, database, cache etc.

Make sure you've cloned this repository and switch to the directory before executing following commands.

### Setup Environment Variables

Copy the example docker environment file to `.env`:

For local setup
```
cp env-local .env
```
If you want to see what this file contains, consult the [documentation](https://github.com/frappe/frappe_docker/blob/develop/docs/single-bench.md).