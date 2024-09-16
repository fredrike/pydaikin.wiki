Daikin specific settings from: https://www.home-assistant.io/integrations/logger/

```yaml
# Example configuration.yaml entry
logger:
  default: warning
  logs:
    homeassistant.components.mqtt: warning

    # log level for the `aiohttp` Python package
    aiohttp: debug

    # log level for the `pydaikin` Python package
    pydaikin: notset
```

It is also possible to change log level via an [action](https://www.home-assistant.io/docs/tools/dev-tools/#actions-tab) command: https://www.home-assistant.io/integrations/logger/#action-set_level

```yaml
action: logger.set_level
data:
  homeassistant.components.daikin: debug
  pydaikin: debug
```` 
