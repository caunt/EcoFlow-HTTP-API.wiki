## Set environment variables to configure [**EcoFlow-MQTT-API**](https://github.com/caunt/EcoFlow-MQTT-API).

### ⚠️ Required
#### 🔐 Authentication

Choose **one**:

| Method | Variables |
|--------|-----------|
| 📱 **App** *(preferred)* | `ECOFLOW_USERNAME` + `ECOFLOW_PASSWORD` |
| 🔑 **Open API** | `ECOFLOW_ACCESS_KEY` + `ECOFLOW_SECRET_KEY` |

---

### Optional
#### Logging

| Variable | Default | Example |
|----------|---------|---------|
| `ECOFLOW_VERBOSE_LOGGING` | `false` | `true` |

#### Polling

| Variable | Default | Example |
|----------|---------|---------|
| `ECOFLOW_POLLING_INTERVAL_SECONDS` | `15` | `-1` |

#### EcoFlow

| Variable | Default |
|----------|---------|
| `ECOFLOW_APP_API_URI` | `https://api.ecoflow.com` |
| `ECOFLOW_OPEN_API_URI` | `https://api-e.ecoflow.com` |

#### Web Server

| Variable | Default | Example |
|----------|---------|---------|
| `URLS` | `http://localhost:8080;` | `http://*:8080;` |
| `HTTP_PORTS` | `‎ ` | `8080;` |