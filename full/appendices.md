## Appendix: Error codes

| Code | Name            | What the sensor does                      |
| ---- | --------------- | ----------------------------------------- |
| 1    | `unknownSensor` | Stops sending until it is registered      |
| 2    | `invalidValue`  | Discards the measurement                  |
| 3    | `serverBusy`    | Waits, then sends the measurement again   |

{table-caption="Error codes"}

### Sending a measurement again

After `serverBusy`, the sensor should wait 30 seconds before it sends the measurement again.

## Appendix: Change history

| Version | Date       | Changes       |
| ------- | ---------- | ------------- |
| 1.0     | 2026-12-01 | First version |

{table-caption="Change history"}
