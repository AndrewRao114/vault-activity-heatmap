<div align="center">

# Vault Activity Heatmap

Turn your Obsidian writing history into a focused, cross-device contribution dashboard.

<p>
  <a href="obsidian://show-plugin?id=vault-activity-heatmap"><img src="https://img.shields.io/badge/Install_in_Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" alt="Install Vault Activity Heatmap in Obsidian"></a>
</p>

<p>
  <a href="https://github.com/AndrewRao114/vault-activity-heatmap/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/AndrewRao114/vault-activity-heatmap/ci.yml?branch=master&label=build" alt="Build status"></a>
  <a href="https://github.com/AndrewRao114/vault-activity-heatmap/releases"><img src="https://img.shields.io/github/v/release/AndrewRao114/vault-activity-heatmap?label=release" alt="Latest release"></a>
  <a href="https://github.com/AndrewRao114/vault-activity-heatmap/releases"><img src="https://img.shields.io/github/downloads/AndrewRao114/vault-activity-heatmap/total?label=downloads" alt="Downloads"></a>
  <a href="https://github.com/AndrewRao114/vault-activity-heatmap/stargazers"><img src="https://img.shields.io/github/stars/AndrewRao114/vault-activity-heatmap?style=flat&label=stars" alt="GitHub stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
</p>

<p><strong>Desktop</strong> &middot; <strong>iOS</strong> &middot; <strong>Android</strong></p>

<img src="assets/screenshots/heatmap-day-detail.png" alt="Vault Activity Heatmap day detail panel" width="920">

</div>

A GitHub-style contribution graph for your Obsidian vault, with daily tasks,
edit timelines, AI weekly/monthly summaries, notifications, and panel-only
visual themes.

Vault Activity Heatmap turns your note-taking rhythm into a quiet dashboard:
touch one note and the day lights up faintly; work across a folder or several
notes and the square gets darker. Click a day to review what changed, what you
planned, and what still needs attention.

## Table of contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [Mobile and sync](#mobile-and-sync)
- [Settings](#settings)
- [Privacy and risk](#privacy-and-risk)
- [Installation](#installation)
- [Support and contributing](#support-and-contributing)
- [Development](#development)
- [Roadmap](#roadmap)

## Features

| Feature | What it does |
| --- | --- |
| Daily activity heatmap | Shows one square per day, with stronger color for heavier writing days. |
| Folder filtering | View the whole vault or focus on one folder such as daily notes, projects, or research. |
| Markdown activity tracking | Records created/edited notes through Obsidian's vault APIs and supports rename/move events. |
| Day detail panel | Click a square to see tasks, notes edited, and a timestamped edit timeline. |
| Clean note labels | Shows short file names by default, with a one-click "Show paths" toggle when full paths matter. |
| Daily Notes tasks | Add and complete Microsoft To Do-style tasks inside the same notes created by Obsidian's official Daily Notes core plugin. |
| Legacy-note migration | Preview and copy dated reflection notes into Daily Notes with collision checks, backups, and no automatic deletion. |
| Edit sessions | Groups rapid saves into short sessions such as `14:31-14:45 | +240 B | 6 saves`. |
| AI summaries | Optional weekly/monthly summaries using your own Anthropic or OpenAI-compatible API key. |
| Notifications | Optional desktop notifications and phone/webhook pings through ntfy or compatible endpoints. |
| Panel themes | Customize only this plugin panel with RGB colors, image backdrops, and looping MP4/WebM video backdrops. |
| Cross-device dashboard | Merge activity from desktop, iOS, and Android through your existing vault sync provider. |

## Screenshots

### Heatmap and day detail

![Vault Activity Heatmap showing a selected day with tasks, edited notes, and an edit timeline](assets/screenshots/heatmap-day-detail.png)

### Appearance settings

![Appearance settings for RGB heatmap colors and panel backdrops](assets/screenshots/appearance-settings.png)

### AI summaries and notifications

![AI summaries and notifications settings for provider, API key, and automatic summaries](assets/screenshots/ai-summaries-settings.png)

## Quick start

1. Open the heatmap from the ribbon calendar icon, or run `Open activity heatmap`.
2. Click a day square to inspect notes, tasks, and edit sessions.
3. In plugin settings, choose **Connect and review** to import this device's
   core Daily Notes binding and open the read-only migration preview.
4. Right-click a day square, or long-press it on mobile, to add a task to that
   day's Daily Note.
5. If you previously used the separate reflection folder, choose **Review
   migration** before removing or archiving anything.
6. Run `Backfill history from existing file dates` if you want existing notes to appear immediately.
7. Optional: configure AI summaries and notifications in the plugin settings.

## Mobile and sync

Cross-device dashboard synchronization is available in `1.4.0`. Back up the
vault before the first multi-device migration and keep every connected device
on the same plugin version.

| Platform | Interface | Support |
| --- | --- | --- |
| Windows, macOS, Linux | Sidebar panel | Supported |
| iPhone and Android phone | Full-width view with day-detail sheet | Supported |
| iPad and Android tablet | Resizable panel | Supported |

The plugin does not operate a sync server. Its conflict-safe dashboard state is
carried by the same provider that synchronizes your vault. Obsidian Sync is the
recommended option for Windows/macOS/iOS/Android combinations. Enable active and
installed community plugin synchronization on every device.

Local changes are queued within 750 ms and forced to disk within 3 seconds. The
open dashboard refreshes as soon as Obsidian reports an external settings
change. Network delivery time remains provider-dependent, and mobile operating
systems may defer delivery while Obsidian is backgrounded.

See [Mobile and cross-device synchronization](docs/mobile-sync.md) for setup,
limitations, and troubleshooting.

## Settings

### Tracking

- Choose whether intensity uses distinct notes or total edits.
- Set activity thresholds such as `1, 3, 6, 10`.
- Exclude folders like templates, archives, or attachments.
- Choose the number of weeks shown and the week start day.

### Daily Notes tasks

- Use **Connect and review** to import the Daily Notes core plugin's folder,
  filename format, and template before previewing any legacy-note changes.
- Check each device for configuration mismatches before writing tasks.
- Configure the heading where tasks are inserted.
- Toggle task and timeline sections in the detail panel.
- Preview and copy legacy notes with the built-in migration assistant.

Obsidian does not currently expose a public arbitrary-date Daily Notes API.
Vault Activity Heatmap therefore imports the core plugin's on-disk configuration
only after an explicit action and performs runtime note operations through
public Vault APIs. It does not access `internalPlugins`, global `app`, or another
plugin's private instance. See
[Daily Notes integration and migration](docs/daily-notes-integration.md).

### AI summaries

AI summaries are optional and require your own API key.

Supported providers:

- Anthropic
- OpenAI-compatible endpoints

The plugin gathers edited-note excerpts and activity stats, then writes weekly
or monthly summaries into your vault. It does not upload your whole vault; it
only sends the context needed for the requested summary.

API keys and webhook URLs use Obsidian's secure, device-local SecretStorage.
Select or create the required secret independently on each device. Neither the
secret value nor that device's selected secret identifier is synchronized.

### Panel themes

Customize only this plugin panel, without changing your Obsidian theme:

- RGB/hex heatmap square color
- Empty-square color
- Panel text color
- Panel background color
- Image backdrop from a vault path or URL
- Looping muted MP4/WebM backdrop
- Dim and blur controls for readability

## Privacy and risk

Vault Activity Heatmap is designed to keep normal tracking local. Network access
only happens when you enable features that need it.

| Area | Behavior |
| --- | --- |
| Local storage | Mergeable metadata is stored in plugin `data.json`; device preferences and that device's recovery shard stay in vault-scoped local storage. |
| Vault enumeration | The plugin can enumerate vault files for heatmap counts, folder filters, and backfill. |
| Vault reads | The plugin reads note content for daily task parsing, migration previews/backups, and optional AI summary excerpts. |
| Vault writes | The plugin writes tasks, copy-first migration results, and generated summary notes through Obsidian's vault APIs. |
| Network requests | Normal heatmap tracking is local. Remote backdrop URLs, AI summaries, and webhook/phone notifications are opt-in network features. |
| API keys | API keys, webhook URLs, and each device's secret selections use device-local Obsidian storage and are omitted from `data.json`. |
| Synced metadata | If plugin configuration sync is enabled, the provider receives note paths, timestamps, counts, sessions, and device identifiers. |
| Release provenance | Release assets are built by GitHub Actions and include artifact attestations. |

Ways to keep your risk lower:

- Leave AI summaries disabled unless you need them.
- Use a limited API key for AI summaries instead of a personal all-purpose key.
- Keep webhook/ntfy notification URLs private.
- Exclude private folders that should not appear in activity stats.
- Review `.obsidian/plugins/vault-activity-heatmap/data.json` before sharing your vault; it contains activity metadata but not API secrets.
- Install only from the official release assets: `manifest.json`, `main.js`, and `styles.css`.

## Installation

### From Obsidian Community Plugins

Use the [direct install link](obsidian://show-plugin?id=vault-activity-heatmap),
or install it from:

`Settings -> Community plugins -> Browse -> Vault Activity Heatmap`

### Manual install

1. Download the latest release from
   [Releases](https://github.com/AndrewRao114/vault-activity-heatmap/releases).
2. Copy these files into:
   `<your vault>/.obsidian/plugins/vault-activity-heatmap/`
   - `manifest.json`
   - `main.js`
   - `styles.css`
3. Restart Obsidian or reload community plugins.
4. Enable **Vault Activity Heatmap**.
5. Run **Backfill history from existing file dates** if you want existing notes
   to appear immediately.

## Support and contributing

- [Report a bug](https://github.com/AndrewRao114/vault-activity-heatmap/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/AndrewRao114/vault-activity-heatmap/issues/new?template=feature_request.yml)
- [Read the contributing guide](CONTRIBUTING.md)
- [Report a security issue privately](https://github.com/AndrewRao114/vault-activity-heatmap/security/advisories/new)

## Development

Use Node.js 22 and npm, matching the validation workflow. From a clean checkout:

```bash
npm ci
npm run test
npm run build
npm run typecheck
```

For iterative development, run `npm run dev` separately. It watches for source
changes and rebuilds `main.js` until you stop it with `Ctrl+C`.

Release assets are the three compiled plugin files:

- `manifest.json`
- `main.js`
- `styles.css`

## Roadmap

- Additional summary providers
- Optional summary templates
- Optional encrypted dashboard relay research after provider-latency testing
- Native widgets or quick capture only if they justify a future companion app

## License

MIT. See [LICENSE](LICENSE).
