# pi-playwright-cli-wrapper

A pi package with a skill that gives the agent "eyes and hands" in the **user's live browser** (Chrome/Edge): attach via `playwright-cli`, snapshots into files, tab and domain policy, secret hygiene. The package carries no browser stack of its own — it wraps `playwright-cli` with rules.

## Prerequisites

- Node 20+
- `playwright-cli` ≥ 0.1.25: `npm i -g @playwright/cli` (identical on macOS, Linux, Windows). Check: `playwright-cli --version`.
- Chrome or Edge (Chrome 144+ for the built-in remote debugging). **Safari is not supported.**

## Enabling remote debugging (per OS)

Browser steps are the same on all OSes (Chrome 144+):

1. Open `chrome://inspect/#remote-debugging`.
2. Enable "Allow remote debugging for this browser instance".
3. Click **Allow** in the Chrome dialog on every attach (the dialog appears for each connection).

Per-OS differences are only in how the browser is launched and managed:

### macOS

- Launch/relaunch: `open -a "Google Chrome"` (or "Chrome Canary" / Microsoft Edge by name).
- Relaunch with a flag (alternative to the checkbox): `open -a "Google Chrome" --args --remote-debugging-port=9222`, then attach via `playwright-cli attach --cdp=http://localhost:9222`.

### Linux

- Launch: `google-chrome` or `microsoft-edge`.
- Relaunch with a flag: `google-chrome --remote-debugging-port=9222`, then attach via `playwright-cli attach --cdp=http://localhost:9222`.

### Windows

- Launch: Start menu / shortcut, or `start chrome`.
- Relaunch with a flag: `start chrome --remote-debugging-port=9222` (in `cmd.exe`/PowerShell remember to escape `&` in URLs — see the Windows section of the skill), then attach via `playwright-cli attach --cdp=http://localhost:9222`.

### Alternative: extension mode

`playwright-cli attach --extension=chrome` — via the official Microsoft extension (`microsoft/playwright`, Apache-2.0). Survives browser restarts, the port is random; the extension must be installed into the profile manually.

## Installing the package

```bash
pi install git:github.com/<owner>/pi-playwright-cli-wrapper
# or locally
pi install /Users/misha-radchenko/Skills/pi-playwright-cli-wrapper
```

Then `/reload` in a pi session. Check: the `pi-playwright-cli-wrapper` skill is visible in the skill list.

**About the official skill.** Do NOT install the official `playwright-cli` skill (`playwright-cli install --skills[=agents]`): the command reference ships inside the CLI's npm package (`$(npm root -g)/@playwright/cli/skills/playwright-cli/`), and our skill references it. If the official skill happens to be installed in pi scan paths (`~/.agents/skills`, `.agents/skills`), our skill supersedes it: policy lives here, the reference lives in the npm copy.

## Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| `DevToolsActivePort file not found` | Remote debugging is not enabled (steps above) |
| Attach hangs 30 s and dies on timeout | Allow was not clicked in Chrome; pass the config with `cdpTimeout: 0` (`config/playwright-cli.json` from the package) |
| `Playwright Extension not found` | The Microsoft extension is not installed (extension mode) |
| Zombie sessions | `playwright-cli list`, cleanup — `playwright-cli kill-all` |

## Security

Attaching to a live profile means access to the **entire profile**: cookies, tabs, localStorage. Tab and domain limits are **skill policy, not a browser sandbox** (there is no browser sandbox for CDP). The remote debugging port is reachable by any local process while the checkbox is on. Secrets (cookie/token values) stay out of the transcript by skill rules, but that is agent discipline, not a guarantee.
