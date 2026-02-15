# esphome-vl53l1x

ESPHome external component for the VL53L1X time-of-flight distance sensor, using the [Pololu VL53L1X Arduino library](https://github.com/pololu/vl53l1x-arduino).

Works on ESP8266 (D1 mini) and ESP32.

## Wiring

| TOF400C-VL53L1X | D1 mini |
|-----------------|---------|
| GND | GND |
| VIN | 5V |
| SDA | D2 (GPIO4) |
| SCL | D1 (GPIO5) |
| XSHUT | D5 (GPIO14) *(optional but recommended)* |

> **Note:** Connect VIN to 5V (not 3.3V). The onboard LDO regulator on the TOF400C requires more than 3.3V input to output a stable 3.3V to the sensor.

## Usage

```yaml
external_components:
  - source: github://stevendejongnl/esphome-vl53l1x
    components: [tof_vl53l1x]

i2c:
  sda: D2
  scl: D1
  frequency: 400kHz

sensor:
  - platform: tof_vl53l1x
    name: "Distance"
    update_interval: 300ms
```

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `update_interval` | 300ms | How often to read the sensor |

Distance mode is set to **Medium** (up to ~3m), suitable for most indoor use cases.

## Example

See [`examples/tv_distance_sensor.yaml`](examples/tv_distance_sensor.yaml) for a full example including:
- Adjustable threshold and hysteresis via HA number entities
- Smart hysteresis logic to avoid state flickering
- "Too Close To TV" binary sensor with delayed on/off

## Why not the soldierkam component?

The [soldierkam/vl53l1x_sensor](https://github.com/soldierkam/vl53l1x_sensor) component has an initialization bug on ESP8266 that causes every reading to return range status `0x0D` (hardware calibration failure). This component uses the Pololu library directly, which initializes the sensor correctly.
