# Sonoff TRVZB Templates

Home Assistant template entities for Sonoff TRVZB device automation.

## Templates

### Sonoff TRVZB - Seasonal Pause (Boolean Helper)

[`sonoff-seasonal-pause.yaml`](sonoff-seasonal-pause.yaml)

This template creates a binary sensor helper that indicates whether the heating season is active based on meteorological seasons and outside temperature.

**Features**
- Seasonal Control: Activates during heating season (September-February)
- Temperature Threshold: Deactivates when outside temperature exceeds a threshold (default: 20°C)
- Dual Control Mechanism: Combines seasonal logic with temperature-based logic
- Custom icon: Shows radiator icon when heating is active, radiator-off when inactive

**Logic**
- The binary sensor is **ON** when:
  - Current month is September, October, November, December, January, or February
  - AND outside temperature is below the configured threshold

**Requirements**
- Replace `weather.your_weather_entity` with your actual weather entity
- Adjust the threshold value (default: 20) as needed

## Installation

1. Copy the YAML content to your Home Assistant `configuration.yaml` file under the `template:` section, or
2. Use the template to create a **Helper Binary Sensor** in Home Assistant:
   - Go to Settings → Devices & Services → Helpers → Create Helper → Template Binary Sensor
   - Copy the state template from the YAML file
3. Restart Home Assistant or reload templates

## Contributing

These templates were created with the assistance of AI. Feel free to modify and adapt them to your needs.
