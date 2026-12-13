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
