## System overview

A sensor measures a room and sends the result to a server through a gateway.

<figure>

```mermaid
graph LR
  S[Sensor] --> G[Gateway]
  G --> V[Server]
```

<figcaption>System overview</figcaption>
</figure>

### Roles

1. The **sensor** measures temperature and humidity.
2. The **gateway** forwards messages. It does one of two things:
   - sends each message immediately
   - keeps messages until the server is available
3. The **server** stores the measurements.

{:page-break}

### Reporting a measurement

The sensor waits for a confirmation, as [Figure Reporting sequence]() shows.

![Reporting sequence](images/reporting-sequence.png)
