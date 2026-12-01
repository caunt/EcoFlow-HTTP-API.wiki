| Endpoint | Description |
|----------|-------------|
| `GET /` | All devices |
| `GET /{serialNumber}` | Single device |
| `GET /history` | History usage |
| `GET /{serialNumber}/history` | Single device history |
| `GET /history/export` | Whole history, compressed |

Add `?flat` for plain-text `key=value` output.

`GET /` and `GET /history/export` are disabled when serial numbers are hidden, see [Configuration](https://github.com/caunt/EcoFlow-HTTP-API/wiki/Configuration#privacy).

### History

Every change of every device value is kept in memory, see [Configuration](https://github.com/caunt/EcoFlow-HTTP-API/wiki/Configuration#history) for its limits.

| Parameter | Description | Example |
|-----------|-------------|---------|
| `from` | Start of the time span. Unix milliseconds, or milliseconds relative to now when not positive. Defaults to the oldest kept. | `-3600000` |
| `to` | End of the time span, same format. Defaults to now. | `1764345600000` |
| `fields` | Comma-separated value paths. A path also selects everything inside it. Defaults to all. | `pd.soc,inv` |
| `flat` | Plain-text `time key=value` output. | |

```sh
curl "http://localhost:8080/{serialNumber}/history?from=-3600000&fields=pd.soc"
```

```json
{
  "from": 1764342000000,
  "to": 1764345600000,
  "fields": ["pd.soc"],
  "initial": [54],
  "changes": [[1764342417520, 0, 55], [1764343802107, 0, 56]]
}
```

| Property | Description |
|----------|-------------|
| `fields` | Paths of the selected values |
| `initial` | Value of every field at `from`, `null` if it had none yet |
| `changes` | Every change after that as `[time, index in fields, value]`, oldest first |

All times are Unix milliseconds.

### History export

`GET /history/export` returns everything the history holds as one [protobuf](https://protobuf.dev) message. Blocks are sent as they are stored, still compressed with Brotli, so the file is about as big as the memory the history uses.

```sh
curl -o history.pb "http://localhost:8080/history/export"
```

The format and how to read it are described in [history.proto](https://github.com/caunt/EcoFlow-HTTP-API/blob/main/src/EcoFlow.Mqtt.Api/History/history.proto).
