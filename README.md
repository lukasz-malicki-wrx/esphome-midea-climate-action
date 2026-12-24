# ESPHome midea component with climate action

Test build of the ESPHome `midea` component that reports the climate action (`hvac_action` in Home Assistant).
It is based on [esphome/esphome#22836](https://github.com/esphome/esphome/pull/22836) by Gábor Frank, adapted to ESPHome 2026.11.3.

```yaml
external_components:
  - source: github://lukasz-malicki-wrx/esphome-midea-climate-action@main
    components: [midea]

climate:
  - platform: midea
    climate_action: true
```

License: same as ESPHome, see [LICENSE](LICENSE).
