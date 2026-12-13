## Messages

### Measurement message

A sensor sends one JSON object for each measurement:

```json
{
  "sensor": "room-101",
  "time": "2026-12-01T09:30:00Z",
  "temperature": 21.5,
  "humidity": 45
}
```

### Confirmation message

The server answers with the time of the measurement it stored:

```json
{
  "sensor": "room-101",
  "stored": "2026-12-01T09:30:00Z"
}
```

### Errors

When the server cannot store a measurement, it answers with a code from [Table Error codes]().
