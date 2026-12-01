All configuration is made by environment variables.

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

#### History

| Variable | Default | Example |
|----------|---------|---------|
| `ECOFLOW_HISTORY_MAX_AGE_DAYS` | `30` | `7` |
| `ECOFLOW_HISTORY_MAX_SIZE_MEGABYTES` | `100` | `-1` |

History is kept in memory only and is lost on restart. The oldest part is dropped once either limit is reached. A value that is not positive disables it.

#### Privacy

| Variable | Default | Example |
|----------|---------|---------|
| `ECOFLOW_HIDE_SERIAL_NUMBERS` | `false` | `true` |

When `true`, serial numbers are never listed: `GET /` and `GET /history/export` are disabled, and an unknown serial number no longer lists the existing ones. A device can only be read by a serial number that is already known.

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