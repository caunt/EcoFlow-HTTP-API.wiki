Welcome!

- [Configuration](https://github.com/caunt/EcoFlow-MQTT-API/wiki/Configuration)
- [Supported platforms](https://github.com/caunt/EcoFlow-MQTT-API/wiki/Supported-platforms)
- [API](https://github.com/caunt/EcoFlow-MQTT-API/wiki/API)

## Run with Docker

```sh
docker run --rm --pull=always \
  -e ECOFLOW_USERNAME=you@example.com \
  -e ECOFLOW_PASSWORD=your_password \
  -p 8080:8080 \
  ghcr.io/caunt/ecoflow-mqtt-api
```

## Run directly

```sh
ECOFLOW_USERNAME="you@example.com" ECOFLOW_PASSWORD="your_password" ./EcoFlow.Mqtt.Api
```