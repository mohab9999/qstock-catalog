# qstock-catalog

The phone-model catalog used by **QStock** (النواقص), the shortages program for a phone-repair shop.
It is a plain JSON array; each row is `{brand, name, code, aliases, year, src}`.

- `models.json` — the full catalog the app reads: **13,951** rows, every row has a factory code.
- `models-apache.json` — an Apache-2.0-only subset: **8,758** rows, built from `bsthen/device-models` alone.
  Swap the app's catalog address to this file if the CC BY-NC-SA rows must be dropped.

The app does not need this file to work: it ships with the same 13,951 rows inside the program and
refreshes from `models.json` in the background when there is internet.

## Sources

| Source | Licence | What was used |
| --- | --- | --- |
| [bsthen/device-models](https://github.com/bsthen/device-models) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | `devices.json`, brand + model name + factory code |
| [KHwang9883/MobileModels](https://github.com/KHwang9883/MobileModels) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | brand model lists, model name + code |

Rows carry a `src` field naming the source they came from.

See [LICENCE-NOTICE.md](LICENCE-NOTICE.md) for the full notice and the Apache-2.0 text.
