## Operation

This chapter is in a subfolder of the document, `chapters/operation.md`. It describes how a sensor works after it is registered.

### Normal operation

A sensor sends a measurement each time the `interval` in [Settings](#settings) ends. The gateway forwards the measurement and returns the confirmation, as [Figure Confirmation path]() shows.

![Confirmation path](images/reporting-sequence.png)

{:page-break}

### Sensor states

A sensor shall always be in one of the states in [Table Sensor states]().

| State     | When                                    | What the sensor does                    |
| --------- | --------------------------------------- | --------------------------------------- |
| `active`  | The server confirms measurements        | Sends a measurement at each interval    |
| `waiting` | The server answers with `serverBusy`    | Waits, then sends the measurement again |
| `stopped` | The server answers with `unknownSensor` | Sends nothing until it is registered    |

{table-caption="Sensor states"}

For the waiting time, see [A.1. Sending a measurement again](#a1-sending-a-measurement-again).

{:inc assets/ files="sample-note.md"}
