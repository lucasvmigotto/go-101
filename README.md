# go-101

## Development

### Requirements

* [Docker CE](https://docs.docker.com/engine/install/)
* [DevContainers](https://code.visualstudio.com/docs/devcontainers/containers)
  * [Tutorial](https://code.visualstudio.com/docs/devcontainers/tutorial)
* [Dev Cotainers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### Environment setup

1. Clone

    * _https_

        ```bash
        git clone https://github.com/lucasvmigotto/go-101.git
        ```

    * _ssh_

        ```bash
        git clone git@github.com:lucasvmigotto/go-101.git
        ```

### Useful commands

#### PostgrSQL Docker Compose Service

```bash
# Start the service
docker compose up [-d | --detach] postgres
```

```bash
# Use the PSQL CLI
docker compose exec -it postgres psql -U postgres -d java_tbt
```

#### Application

```bash
# Application start
make run

# Application build
make build

# Application tests
make test

# Application integration tests
make itest

# Build and test the application
make all
```

## References

* [Go Blueprint](https://github.com/Melkeydev/go-blueprint)
* [Gin Web Framework](https://gin-gonic.com/en/docs/)
