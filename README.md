# versies

The newest version of each of my apps, for the apps themselves: an app reads its own file about once a day and says so when there is a newer version. There is nothing to download here.

Each app has its own folder with a `version.json`:

```json
{
  "version": "1.0.0",
  "date": "2027-01-05"
}
```

- `version`: the newest version, written as in [PEP 440](https://peps.python.org/pep-0440/).
- `date`: the day it was published, as `yyyy-mm-dd`.

| App | File |
|---|---|
| Automatiseren | [`automatiseren/version.json`](automatiseren/version.json) |

The files are written by the release script of each app. The names of this repository and its folders stay as they are: apps that are already installed look here.
