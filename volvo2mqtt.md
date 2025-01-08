Now volvo2mqtt has been archived, some of you are migrating to this integration. While both projects use the same API, there are a few differences. If you have feedback on this, please go to the discussions tab instead of opening an issue.

## Climate status

The volvo2mqtt add-on has a switch to manage the climatization. However, that switch assumes the state since the climate status is not accessible via the Volvo API. If you'd start/stop the climatization from the Volvo app, or the car stopped it early, volvo2mqtt would not know about it.

This integration focuses on what is available in the Volvo API. This public API has fewer features than what the Volvo app can do. Reading the climate state is one of them. So unfortunately no indication of the actual climate state.

## Estimated charging finish time

The Volvo API only returns the "estimated charging time". If you want a finish time, you can do so by creating a helper sensor. See [here](https://community.home-assistant.io/t/volvo-cars-integration/796417/104?u=thomas_be) and [here](https://community.home-assistant.io/t/volvo-cars-integration/796417/105?u=thomas_be) for an example.

## Last update data

In volvo2mqtt this shows the timestamp of the last data refresh. This is not available in this integration because I think it doesn't bring any added value.

Each sensor does include an "API timestamp" attribute indicating the timestamp of when the value was last retrieved from the vehicle. Keep in mind that this is not the same as the last data refresh. The car does not always update its data in real-time, e.g. odometer only when stopped.

## Binary sensors

Some of the entities are now binary sensors. When there is a problem with tyres, service warning, or oil level, the details of the problem will be available in an attribute.