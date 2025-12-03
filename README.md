# Pipe Temperature Monitor

A simple setup to monitor pipe surface temperatures using ESP32, DS18B20 sensors, MQTT, and Home Assistant.

## Hardware

- ESP32-C3
- 2x DS18B20 waterproof probes (-55°C to +125°C)
- 1x 4.7kΩ resistor (pull-up for the data line)
- USB power supply

## Wiring

Both sensors connect in parallel to a single GPIO pin (OneWire supports multiple devices on one bus):

```
Sensor 1 & 2 VCC (Red)     →  3.3V
Sensor 1 & 2 GND (Black)   →  GND
Sensor 1 & 2 Data (Yellow) →  GPIO4

4.7kΩ resistor between 3.3V and GPIO4
```

## ESPHome Configuration

### Initial config to discover sensor addresses

On first setup, use `index` to let ESPHome find the sensors automatically:

```yaml
esphome:
  name: temp-monitor
  friendly_name: Temperature Monitor

esp32:
  board: esp32-c3-devkitm-1

wifi:
  ssid: "your_wifi_ssid"
  password: "your_wifi_password"
  fast_connect: true
  output_power: 8.5

logger:
  level: DEBUG

ota:
  platform: esphome

mqtt:
  broker: 192.168.1.50  # Your MQTT broker IP
  port: 1883

one_wire:
  - platform: gpio
    pin: GPIO4

sensor:
  - platform: dallas_temp
    index: 0
    name: "Pipe Temperature 1"
    update_interval: 30s
    filters:
      - filter_out: nan

  - platform: dallas_temp
    index: 1
    name: "Pipe Temperature 2"
    update_interval: 30s
    filters:
      - filter_out: nan
```

### Finding sensor addresses

Flash the initial config:

```bash
python3 -m venv .env
. .env/bin/activate
pip install esphome
esphome run temp_monitor.yaml
```

For the below to be able to flash your usb device for the first time, it might be needed to add the user to the `dialout` group.
In this case `esphome` should inform you of the command:

```
sudo usermod -a -G dialout $(whoami)
```

A logout/login will be needed in this case to pick up the new group.


Check the boot logs for discovered addresses:

```
[10:23:45][C][dallas.sensor:077]: Found sensors:
[10:23:45][C][dallas.sensor:082]:   0x1c0000031edd2a28
[10:23:45][C][dallas.sensor:082]:   0x2808b3a209000052
```

### Final config with explicit addresses

Replace `index` with actual addresses for reliable sensor identification across reboots:

```yaml
sensor:
  - platform: dallas_temp
    address: 0x1c0000031edd2a28
    name: "Pipe Temperature 1"
    update_interval: 30s
    filters:
      - filter_out: nan

  - platform: dallas_temp
    address: 0x2808b3a209000052
    name: "Pipe Temperature 2"
    update_interval: 30s
    filters:
      - filter_out: nan
```

Using `index` works but sensor order may swap after reboot. Explicit addresses guarantee each name maps to the same physical probe.

## MQTT Broker Setup (Mosquitto)

### Installation

```bash
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

### Configure for network access

By default, Mosquitto 2.x only listens on localhost. Edit `/etc/mosquitto/mosquitto.conf`:

```
listener 1883 0.0.0.0
allow_anonymous true
```

Restart and verify:

```bash
sudo systemctl restart mosquitto
ss -tlnp | grep 1883  # Should show 0.0.0.0:1883
```

Open firewall if needed:

```bash
sudo ufw allow 1883/tcp
```

### Testing

Subscribe to all messages:

```bash
mosquitto_sub -h localhost -t '#' -v
```

Subscribe to temperature sensors only:

```bash
mosquitto_sub -h localhost -t 'temp-monitor/sensor/#' -v
```

## Home Assistant Setup

### Run with Docker

```bash
docker run -d \
  --name homeassistant \
  --restart=unless-stopped \
  -v /opt/homeassistant:/config \
  -p 8123:8123 \
  homeassistant/home-assistant:stable
```

Access at `http://localhost:8123` and complete the onboarding wizard.

### Connect MQTT

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **MQTT**
3. Enter broker details:
   - Broker: `192.168.1.50` (your PC's IP)
   - Port: `1883`
   - Leave username/password blank

ESPHome devices with MQTT auto-discovery will appear automatically.

### View temperature graphs

- Go to **Settings → Devices & Services → MQTT** → click your device
- For a dashboard: **Overview → Edit Dashboard → Add Card → History Graph** → select your sensors

## Troubleshooting

### Sensors not detected when wired in parallel

- Check pull-up resistor value (try 3.3kΩ or 2.2kΩ for long wires)
- Try powering sensors from 5V instead of 3.3V
- Test each sensor individually to rule out counterfeits
- Enable debug logging: `logger: level: DEBUG`

### ESPHome reboots every 15 minutes

If not using Home Assistant's native ESPHome integration, remove the `api:` block from your config or disable the reboot timeout:

```yaml
api:
  reboot_timeout: 0s
```

### MQTT not receiving messages

- Verify Mosquitto is listening: `ss -tlnp | grep 1883`
- Check ESP logs for WiFi/MQTT connection errors
- Confirm broker IP in ESPHome config matches your PC

