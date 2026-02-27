Welcome!

- [Configuration](https://github.com/caunt/EcoFlow-HTTP-API/wiki/Configuration)
- [Supported platforms](https://github.com/caunt/EcoFlow-HTTP-API/wiki/Supported-platforms)
- [API](https://github.com/caunt/EcoFlow-HTTP-API/wiki/API)

## Run with Docker

```sh
docker run --rm --pull=always \
  -e ECOFLOW_USERNAME=you@example.com \
  -e ECOFLOW_PASSWORD=your_password \
  -p 8080:8080 \
  ghcr.io/caunt/ecoflow-http-api
```

## Run directly

```sh
ECOFLOW_USERNAME="you@example.com" ECOFLOW_PASSWORD="your_password" ./EcoFlow.Mqtt.Api
```