### Does this integration affect the battery of my car?

No. Your car pushes data to Volvo servers based on events happening in the car. This integrations polls the Volvo servers regularly for updates. Your car will only be triggered directly when performing actions (like lock, climate, honk, or flash).

### But the Volvo app shows updates instantly, and it can do this or that.

The Volvo app has access to a more feature-rich API. As a result, this integration cannot provide live updates, display tyre pressure values, start air purifying, schedule climatization, and so on.

However, this integration can do things the Volvo app cannot! For instance, it allows you to honk and flash the lights, view individual light warnings, check the oil level, and more.

### The API documentation shows I can start the engine or view the target battery charge level. Why are these not available?

These features require specific scopes that are not available for the API user. I've reached out to the Volvo developers about this, but I haven't heard back since. Until these scopes are made available, these functionalities cannot be accessed through this integration.

### How can I change the units?

There are 3 places where you can configure units:

* Settings > System > General > Unit system: this affects your whole system.
* Settings > Devices & services > Volvo Cars > Configure entry: only for fuel consumption (because HA doesn't convert this automatically).
* Per entity: this might be useful if you use a mix of metric and imperial.
  * Open an entity
  * Click on the cog button
  * Select the desired `Unit of measurement`
  * Click `Update`