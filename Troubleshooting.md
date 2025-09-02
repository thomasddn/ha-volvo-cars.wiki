## Get debug logs

Go to the integration page and:

1. Enable debug logging
2. Reload, or reproduce the issue
3. Disable debug logging

The moment you disable debug logging, a file will be downloaded to your device. You may remove any non-Volvo entry.

### Via configuration.yaml

```yaml
# https://www.home-assistant.io/integrations/logger/
logger:
  default: info
  logs:
    custom_components.volvo_cars: debug
```

### Via UI

![image](https://github.com/user-attachments/assets/f52ea5e6-78a5-44a9-88d1-fbbe6265119f)

