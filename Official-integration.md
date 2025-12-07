As of **Home Assistant v2025.8.0** there is now an [official Volvo integration](https://www.home-assistant.io/integrations/volvo) — developed by yours truly! But don't jump ship just yet — read on.

> [!IMPORTANT]
> **Check roadmap below** for entity availability!

## What's changed?

- 🔐 Now uses **OAuth**, an industry-standard authentication flow.
- ⏱️ **Four update intervals** are used to fetch data, prioritizing key info first. Check the official docs for details.
- 🔡 **Entity IDs are different**, so updating dashboards and automations will be necessary.

## What's still the same?

- 🗃️ Uses the **same API**, but OAuth unlocks more data!
- 🙇‍♂️ Still maintained (and occasionally cursed at) by your humble dev.

## Why switch?

- New sensors like **charging limit** (sensor only), **current charging power**, and **charging connection state** (now split into two entities).
- Future support for **engine start/stop** is expected soon.
- Once the core version catches up, the **HACS version will be sunset**. Until then, updates will be security-only.

## Do's and don'ts

You _can_ run both the core and HACS versions side by side. If you do, you **MUST use a different API key**!

## Feature comparison / roadmap

The initial core integration release includes sensor entities only. More entity types will roll out in the coming weeks!

Why not all entities at once? Home Assistant requests to make changes as small as possible, limiting it to a single platform at a time. Which I totally understand. It makes it easier to review changes and suggest improvements.

Legend:

- ✅ Included
- 🕵️‍♂️ Under review
- ⏳ To do
- ❌ Won't do
- ❓ To be determined

### Entities

|  | HACS | core |
| - | ---- | ---- |
| Binary sensors | ✅ | ✅ |
| Buttons | ✅ | ✅ |
| Device tracker | ✅ | ✅ |
| Images | ✅ | ❌ |
| Lock | ✅ | ✅ |
| Sensors | ✅ | ✅ |

Images will be added when HA introduces their [device database](https://discord.com/channels/330944238910963714/1346914401508392980/threads/1361754948949512203).

### Other

|  | HACS | core |
| - | ---- | ---- |
| Options | ✅ | ❌ |
| Services | ✅ | ❓ |

No options will be provided — all unit conversions are handled natively by Home Assistant. Users who prefer UK MPG will need to create a template sensor.

At this point, I'm not sure whether services will be added.

## Thank you!

It's been a fun ride so far, and I want to thank _all_ of you — regular users, translators, bug reporters, idea pitchers, and especially the legends who moved a rock or two at Volvo HQ! And of course, everyone who dropped a thank-you, or a "works great!" — don't think it went unnoticed. 🙌

Special thanks to those who donated, you've helped keep this project fuelled! ❤️<br>
Donations are still welcome as I'm nowhere near that Volvo EX90 yet. Just saying, you never know — if some eccentric millionaire wants to donate one to help me "test" this integration more thoroughly... I won't say no. 😁

But hold your tears, this isn't the end. I'll continue working on and improving the official core integration!

[![ko-fi sponsor][kofi-sponsor-shield]][kofi-sponsor]
[![github sponsor][github-sponsor-shield]][github-sponsor]

[kofi-sponsor-shield]: https://img.shields.io/badge/Support_me_on_Ko--fi-%E2%9D%A4-fe8e86?style=for-the-badge&logo=kofi&logoColor=ffffff
[kofi-sponsor]: https://ko-fi.com/N4N7UZ6KN
[github-sponsor-shield]: https://img.shields.io/badge/Support_me_on_GitHub-%E2%9D%A4-fe8e86?style=for-the-badge&logo=github&color=fe8e86
[github-sponsor]: https://github.com/sponsors/thomasddn