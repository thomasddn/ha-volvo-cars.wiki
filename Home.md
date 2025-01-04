## Get debug logs

Go to the integration page and:

1. Enable debug logging
2. Reload or reproduce the issue
3. Disable debug logging

The moment you disable debug logging, a file will be downloaded to your device. You may remove any non-Volvo entry. In case of errors, your VIN is not automatically redacted, so you might want to remove all occurrences.

![image](https://github.com/user-attachments/assets/f52ea5e6-78a5-44a9-88d1-fbbe6265119f)

## Configure units

There are 3 places where you configure units:

* Settings > System > General > Unit system: this affects your whole system.
* Settings > Devices & services > Volvo Cars > Configure entry: only for fuel consumption (because HA doesn't convert this automatically).
* Per entity: this might be useful if you use a mix of metric and imperial.
  * Open an entity
  * Click on the cog button
  * Select the desired `Unit of measurement`
  * Click `Update`

