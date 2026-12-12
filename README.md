# Local Turnstile Route

[English](README.md) | [فارسی](README.fa.md)

> **Fork notice:** This repository is a fork of [firstmuse-ai/local-turnstile-route](https://github.com/firstmuse-ai/local-turnstile-route). All credit for the original skill, playbook, and smoke script goes to **firstmuse-ai**. This fork adds English (`README.md`) and Persian (`README.fa.md`) documentation.

## Overview

Local Turnstile Route is a Cloudflare Turnstile local-route playbook skill for Muse agents, or any agent that can read a skill. It documents how to approach a Turnstile check from a local, headed browser using your own egress, instead of relying only on a cloud-hosted browser session.

**Authorized use only.** Use this skill only on sites and accounts you own or are explicitly authorized to test or automate, and in compliance with each site's terms and applicable law. Do not use it to evade access controls, abuse a service, or access anything you are not permitted to access.

## Contents

| Path | Description |
| --- | --- |
| `SKILL.md` | The skill playbook itself; the authoritative procedure. |
| `skill.yaml` | Skill metadata: name, description, version, author, and license. |
| `scripts/turnstile_smoke.py` | Smoke-test script for checking your local setup. |
| `README.md` | This English documentation. |
| `README.fa.md` | Persian documentation. |
| `LICENSE` | MIT License. |

## Prerequisites

- A local environment that can run a **headed** browser. On Linux, `xvfb-run` can provide a virtual display.
- Your **own** residential or carrier egress (SOCKS5). The skill only describes how to use one; it does not provide an egress. Supply any proxy address through environment variables or local configuration — never hard-code or commit credentials.
- A Python virtual environment with `playwright` installed. `patchright` and `camoufox` are optional fallbacks; Camoufox itself is about 2.5 GB.

## Installation

Put the whole `local-turnstile-route/` directory into your custom-skills directory:

```text
<your-custom-skills-dir>/local-turnstile-route/
  SKILL.md
  skill.yaml
  README.md
  README.fa.md
  scripts/turnstile_smoke.py
```

Then run the smoke test with your own settings supplied through the environment. See the header of `scripts/turnstile_smoke.py` and `SKILL.md` for the current variables and expected output; do not commit real credentials.

## Limitations

- Results are not guaranteed. Turnstile judges the browser session itself, so a session already classified as a bot may keep looping even if the egress changes.
- A local headed browser and your own suitable egress are required; this repository provides neither a browser nor a proxy.
- The browser fallbacks have trade-offs. Camoufox is large and needs its geography, time zone, and language aligned manually with the egress.
- This README is a summary. `SKILL.md` remains the authoritative procedure, and upstream changes may supersede details here.
- Respect rate limits and site terms, and stop if you are not authorized for the target site or account.

## Credit and license

Original work by **firstmuse-ai**: [firstmuse-ai/local-turnstile-route](https://github.com/firstmuse-ai/local-turnstile-route). Thank you for publishing the skill.

Licensed under the MIT License. See [`LICENSE`](LICENSE), and keep the copyright and license notices when redistributing.
