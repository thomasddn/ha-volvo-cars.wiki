
## Going core

### Why the Change?

As many of you already know, Volvo has shut down its old API (Volvo on Call, or VOC), which has caused the existing Home Assistant core integration for Volvo to stop working. The goal is to restore a fully functional core integration based on this project, which already uses Volvo's new API.

### Authentication and Access Limitations

The updated integration will rely on Volvo's official authentication flow. The advantage? You won't need to provide your credentials directly to Home Assistant — you'll sign in through Volvo's official website.

However, there's a drawback. Volvo requires manual approval for access to certain API features, and the chances of getting this approval are slim based on past experiences. As a result, the following commands may not be available:

- Lock/unlock
- Climate control
- Engine start/stop
- Honk and flash

That said, I know of two people with connections inside Volvo who are trying to get these features approved — or at least obtain feedback on the request.

### Development Focus and Timeline

During this migration process, no new features will be developed for the current integration. My focus will be entirely on the core integration. However, I'll address bug fixes as long as they're not minor issues. You can still report them, and they will be considered for the new integration.

It's difficult to estimate a precise timeline — there's a lot to be done, including code refactoring, testing, and Home Assistant's review process. Expect it to take a few months before the integration appears in core. Yes, you read that right. 😉
