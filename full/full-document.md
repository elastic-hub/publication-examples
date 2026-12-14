## Introduction

This document describes how a room sensor sends its measurements to a server. The sensor and the server are invented: use this document to see how each part is written, then replace the content with your own.

### Scope

This document covers:

- the parts of the system, shown in [Figure System overview]()
- the values a sensor reports, listed in [Table Measurements]()
- the messages a sensor sends

It does not cover how a sensor is installed.

### Conventions

The word **shall** marks a requirement. The word **should** marks a recommendation. Names that appear in messages are written as `code`.

{:inc assets/ files="sample-note.md"}

### Related documents

Dates and times follow [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339).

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

## Data model

### Measurements

A sensor shall report every mandatory value in [Table Measurements]().

| Name          | Unit | Range     | Mandatory |
| ------------- | ---- | --------- | --------- |
| `temperature` | °C   | -40 to 85 | Yes       |
| `humidity`    | %    | 0 to 100  | Yes       |
| `battery`     | %    | 0 to 100  | No        |

{table-caption="Measurements"}

### Settings

The server can change the settings in [Table Settings](). This table has more columns than the others, to show how a wide table fits the page.

| Name         | Type    | Unit    | Default | Minimum | Maximum | Description                                      |
| ------------ | ------- | ------- | ------- | ------- | ------- | ------------------------------------------------ |
| `interval`   | Integer | Seconds | 300     | 10      | 86400   | Time between two measurements.                   |
| `retries`    | Integer | None    | 3       | 0       | 10      | Times a sensor repeats an unconfirmed message.   |
| `lowBattery` | Integer | Percent | 20      | 5       | 50      | Level at which a sensor starts to report `battery`. |

{table-caption="Settings"}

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

When the server cannot store a measurement, it answers with a code from [Table Error codes](). Alternataively, visit the [Appendix Error codes](#appendix-error-codes) for more details. Or with the appendix reference (a) [Appendix Error codes](#appendix-a-error-codes), or with the appendix reference (b) [Appendix Sending a Measurement Again](#appendix-a1-sending-a-measurement-again). or with the appendix reference (c) without number [Appendix Sending a Measurement Again](#appendix-a-sending-a-measurement-again).


