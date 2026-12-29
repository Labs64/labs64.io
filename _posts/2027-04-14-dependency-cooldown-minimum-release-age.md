---
layout: post
title: "Dependency Cooldowns: Let New Releases Age Before You Install Them"
description: "A five-day wait keeps many poisoned releases out of your build. How to set a minimum release age in Renovate, npm and uv, with a fast lane for security fixes."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/dependency-cooldown-hero.png
tags:
  - Supply Chain Security
  - Dependency Management
  - Renovate
  - npm
  - Python
  - DevSecOps
  - labs64-io
sitemap:
  images:
    - url: /img/blog/dependency-cooldown-timeline.png
      title: "What a five-day dependency cooldown changes"
---

On March 31, 2026, two poisoned versions of the HTTP library axios appeared on npm. They pulled in an extra package that downloaded a remote access trojan. Anyone whose build picked up "the latest version" at the wrong moment got it, without having done anything careless.

A build that waits a few days before accepting a new release would most likely have skipped them. That is the whole idea of a **dependency cooldown**: you let other people find the bad release first. This post shows how to set one up in three common tools, and how to stop it from delaying security fixes. It is for developers and platform engineers who own a build.

**After reading, you will know:**

- what a minimum release age protects you from, and what it doesn't,
- how to set it in Renovate, npm and uv,
- how to let security fixes through quickly,
- how to check the age of what you have pinned today.

## Why a few days help

Malicious versions of popular packages tend to be noticed quickly, because so many people and scanners look at them. The [pnpm documentation](https://pnpm.io/supply-chain-security){:target="_blank"}{:rel="noopener nofollow"} says the npm registry usually removes affected versions within hours, and pnpm now waits one day by default.

After the axios incident, the US cybersecurity agency [CISA recommended](https://www.cisa.gov/news-events/alerts/2026/04/20/supply-chain-compromise-impacts-axios-node-package-manager){:target="_blank"}{:rel="noopener nofollow"} setting a minimum age of seven days in npm.

![Timeline: a poisoned release is published on day 0 and removed soon after. A build without a cooldown can install it in between; a build with a five-day cooldown first looks at it on day 5, when it is already gone](/img/blog/dependency-cooldown-timeline.png "What a five-day cooldown changes"){:class="blog-center"}

In the Labs64.IO repositories we use five days. There is nothing magic about the number. One day already removes much of the risk, and seven is a sensible choice if you update once a week anyway.

## Where to put the wait

New versions reach you through two doors, and each needs its own lock:

| Door | Example | Where the wait goes |
| --- | --- | --- |
| Update pull requests | A bot proposes a new version | The bot's configuration |
| Fresh resolution | A developer runs `npm install some-package` | The package manager |

The bot alone isn't enough. Renovate [says in its documentation](https://docs.renovatebot.com/key-concepts/minimum-release-age/){:target="_blank"}{:rel="noopener nofollow"} that it doesn't manage transitive dependencies, the packages your packages depend on. The package manager resolves those, so it has to know about the wait too.

### Renovate

All our repositories share [one Renovate preset](https://github.com/Labs64/labs64.io-workspace/blob/master/default.json){:target="_blank"}{:rel="noopener nofollow"}. Reduced to the cooldown, a `renovate.json` looks like this:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "minimumReleaseAge": "5 days",
  "minimumReleaseAgeBehaviour": "timestamp-required",
  "internalChecksFilter": "strict",
  "vulnerabilityAlerts": { "minimumReleaseAge": "0 days" }
}
```

- `internalChecksFilter: strict` keeps the pull request from being opened until the release is old enough. Nobody merges early by accident.
- `timestamp-required` holds back releases whose registry doesn't say when they were published. Our own preset uses `timestamp-optional`, because some of our sources have no timestamps and we would rather see those updates than miss them. Start with the strict value and relax it if you have to.
- `vulnerabilityAlerts` is the fast lane. Renovate lets security updates skip the wait by default; writing it down makes the intention obvious to the next reader.

Check the file before you commit it:

```bash
npx --yes --package renovate -- renovate-config-validator --strict renovate.json
```

### npm

npm 11.10 and later understand `min-release-age`, counted in days. Put it in the project's `.npmrc`:

```ini
min-release-age=5
```

To see it work, resolve the same package twice in an empty folder, with a short and a long wait:

```bash
mkdir cooldown-demo && cd cooldown-demo
for days in 1 60; do
  rm -f package-lock.json
  echo '{"name":"cooldown-demo","version":"1.0.0","private":true}' > package.json
  npm install --package-lock-only --ignore-scripts --min-release-age=$days typescript > /dev/null
  echo "$days days: $(node -p 'require("./package-lock.json").packages["node_modules/typescript"].version')"
done
```

When we ran it on December 29, 2026, one day gave us 7.1.2 and sixty days gave us 7.0.2. Your versions will differ. If they are the same, no newer release came out in the last sixty days.

Packages you publish yourself don't need to wait. The [npm configuration reference](https://docs.npmjs.com/cli/v11/using-npm/config/){:target="_blank"}{:rel="noopener nofollow"} describes `min-release-age-exclude` for them.

### uv

For Python projects managed with uv, add this to `pyproject.toml`:

```toml
[tool.uv]
exclude-newer = "5 days"
```

`uv lock` then ignores files uploaded to the index within the last five days, and the lock file records the setting, so your CI resolves with the same rule.

## The fast lane for security fixes

A cooldown has an obvious cost: the fix for a serious vulnerability is also a new release. During those five days, attackers may know about the hole and you are still running it.

So separate the two cases. Routine updates wait. Updates that close a known vulnerability don't.

There is a trap here. If the bot opens a security pull request at once and your package manager has a wait of its own, the lock file update fails, because the package manager still finds the version too young. Renovate shows this as an artifact error on the pull request. Then a person should look at the release, decide, and lift the wait for that one install. With npm:

```bash
npm install some-package@1.2.3 --min-release-age=0
```

We think that moment of friction is worth having. A new release that calls itself an urgent security fix is also what an attacker would publish.

## How old are your pins today?

This script reads a `requirements.txt` and asks PyPI when each pinned version was uploaded. It uses only the Python standard library. Save it as `ages.py`:

```python
"""How old are my pinned Python packages? Usage: python3 ages.py requirements.txt [min_days]"""
import json, re, sys, urllib.request
from datetime import datetime, timezone

path, min_days = sys.argv[1], int(sys.argv[2]) if len(sys.argv) > 2 else 5
young = 0
for line in open(path):
    pin = re.match(r"\s*([A-Za-z0-9._-]+)(?:\[[^\]]*\])?\s*==\s*([^\s;#\\]+)", line)
    if not pin:
        continue                              # comments, ranges and options are not checked
    name, version = pin.groups()
    with urllib.request.urlopen(f"https://pypi.org/pypi/{name}/{version}/json", timeout=20) as res:
        files = json.load(res)["urls"]
    newest = max(datetime.fromisoformat(f["upload_time_iso_8601"].replace("Z", "+00:00")) for f in files)
    days = (datetime.now(timezone.utc) - newest).days
    young += days < min_days
    print(f"{'WAIT' if days < min_days else 'ok':5}{days:5} days  {name}=={version}")
sys.exit(1 if young else 0)
```

Try it with three pins:

```bash
printf 'requests==2.34.2\nPyYAML==6.0.5\nfastapi==0.168.4\n' > requirements.txt
python3 ages.py requirements.txt
```

```text
ok     228 days  requests==2.34.2
ok      14 days  PyYAML==6.0.5
ok       7 days  fastapi==0.168.4
```

That was our output on December 29, 2026. The script exits with an error if a package is younger than the limit, five days unless you pass another number, so you can run it in CI. It checks only lines with an exact `==` version.

## What a cooldown does not do

- **It doesn't catch patient attackers.** A backdoor that stays unnoticed for weeks passes any reasonable wait.
- **It relies on others looking.** For a package with twelve users, five days may prove nothing.
- **It doesn't replace a lock file.** Install with `npm ci` or `uv sync --locked` in CI, so that builds use the versions you reviewed.
- **It doesn't stop install scripts.** CISA also recommends `ignore-scripts=true` for npm. Test that first, since some packages need their scripts.

## Key takeaways

- **Wait a few days before taking a new release.** One day helps, five to seven is comfortable.
- **Set it in the bot and in the package manager.** They guard different doors.
- **Give security fixes a fast lane,** and let a person open it.
- **Exempt your own packages.** You already know who published them.
- **Keep the lock file.** The cooldown decides what may enter it.

If you change one thing today, add the line to `.npmrc` or `pyproject.toml`. It takes a minute, and the next poisoned release becomes something you read about.

## Related reading

- [What is a justfile? Every project command in one place](/blog/2027/01/11/what-is-a-justfile/)
- [CVE-2026-111497: three enforcement layers](/blog/2026/10/30/cve-2026-111497-three-enforcement-layers/)
