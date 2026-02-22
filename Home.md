# gitdeck

<p align="center">
  <img src="https://github.com/waabox/gitdeck/blob/main/assets/logo-png.png?raw=true" width="30%" alt="gitdeck logo" />
</p>

A terminal UI for monitoring CI/CD pipelines. Run it from any git repository and get an instant overview of pipeline runs and job statuses — no browser required.

Supports **GitHub Actions** and **GitLab CI/CD** (cloud and self-hosted).

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Authentication](#authentication)
- [Interface Overview](#interface-overview)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Log Viewer](#log-viewer)
- [Environment Variables](#environment-variables)
- [Setting up OAuth Apps](#setting-up-oauth-apps)

---

## Installation

### macOS (Homebrew)

```bash
brew tap waabox/gitdeck
brew install gitdeck
```

### Linux — Debian/Ubuntu

```bash
# amd64
wget https://github.com/waabox/gitdeck/releases/latest/download/gitdeck_linux_amd64.deb
sudo dpkg -i gitdeck_linux_amd64.deb

# arm64
wget https://github.com/waabox/gitdeck/releases/latest/download/gitdeck_linux_arm64.deb
sudo dpkg -i gitdeck_linux_arm64.deb
```

### Linux — Fedora/RHEL (RPM)

```bash
sudo rpm -i https://github.com/waabox/gitdeck/releases/latest/download/gitdeck_linux_amd64.rpm
```

### From source

Requires Go 1.24 or later.

```bash
git clone https://github.com/waabox/gitdeck.git
cd gitdeck
go build -o gitdeck ./cmd/gitdeck
mv gitdeck /usr/local/bin/
```

---

## Quick Start

```bash
cd /path/to/your/project
gitdeck
```

gitdeck reads the `origin` remote from `.git/config` and automatically selects the right CI provider (GitHub Actions or GitLab CI).

```bash
# Print version
gitdeck --version
```

---

## Configuration

### Config file location

gitdeck stores its configuration at:

```
~/.config/gitdeck/config.toml
```

The file is created automatically the first time gitdeck saves a token after authentication. You can also create it manually before the first run.

### Full reference

```toml
# Number of recent pipelines to show in the list (default: 3)
pipeline_limit = 3

[github]
# OAuth App Client ID — only needed if you want to use your own app.
# gitdeck ships with a default client_id for github.com so this is optional.
client_id = ""
# OAuth access token. Written here automatically after first login.
# You can also paste a Personal Access Token (PAT) directly.
token = ""

[gitlab]
# OAuth App Application ID — only needed if you want to use your own app.
# gitdeck ships with a default client_id for gitlab.com so this is optional.
client_id = ""
# OAuth access token. Written here automatically after first login.
# You can also paste a Personal Access Token (PAT) directly.
token = ""
# Base URL of your GitLab instance. Leave empty for gitlab.com.
# Required for self-hosted GitLab.
url = ""
```

### Using your own OAuth app

By default gitdeck uses its own pre-registered OAuth apps for github.com and gitlab.com — no configuration needed. However if you prefer to use your own app (for example to keep tokens scoped to your organization, or for a self-hosted instance), register an OAuth app and set `client_id` in the config:

```toml
[gitlab]
client_id = "your_application_id_here"
url = "https://gitlab.yourcompany.com"  # omit for gitlab.com
```

See [Setting up OAuth Apps](#setting-up-oauth-apps) below for step-by-step instructions.

### Using a Personal Access Token instead of OAuth

If you already have a PAT and don't want to go through the OAuth flow, paste it directly into the config:

```toml
[github]
token = "ghp_xxxxxxxxxxxxxxxxxxxx"

[gitlab]
token = "glpat-xxxxxxxxxxxxxxxxxxxx"
```

gitdeck will use the token as-is and skip the OAuth flow entirely.

### Environment variable overrides

Environment variables always take precedence over the config file and require no file at all:

| Variable       | Description                                              |
|----------------|----------------------------------------------------------|
| `GITHUB_TOKEN` | GitHub OAuth token or PAT. Overrides `github.token`.    |
| `GITLAB_TOKEN` | GitLab OAuth token or PAT. Overrides `gitlab.token`.    |
| `GITLAB_URL`   | GitLab instance base URL. Overrides `gitlab.url`.        |

```bash
export GITLAB_TOKEN=glpat-xxxxxxxxxxxxxxxxxxxx
export GITLAB_URL=https://gitlab.yourcompany.com
gitdeck
```

---

## Authentication

### OAuth Device Flow (recommended)

On first run, if no token is present, gitdeck starts the OAuth Device Flow automatically:

```
No GitHub token found. Starting OAuth authentication...
Visit:      https://github.com/login/device
Enter code: ABCD-1234
Waiting for authorization...
Authenticated. Token saved to /Users/you/.config/gitdeck/config.toml
```

The token is saved to the config file — subsequent runs are silent.

### Environment variables

You can skip OAuth entirely by exporting a token directly:

```bash
export GITHUB_TOKEN=ghp_yourtoken
export GITLAB_TOKEN=glpat_yourtoken
```

Environment variables always take precedence over the config file.

---

## Setting up OAuth Apps

### GitHub

1. Go to **Settings → Developer settings → OAuth Apps → New OAuth App**
2. Set any name and homepage URL
3. Set the callback URL to `http://localhost` (unused for device flow)
4. Copy the **Client ID** into `~/.config/gitdeck/config.toml` under `[github]`

### GitLab

1. Go to **User Settings → Applications → Add new application**
2. Enable the `read_api` scope
3. Tick **Allow Device Authorization Grant**
4. Copy the **Application ID** into `~/.config/gitdeck/config.toml` under `[gitlab]`
5. For self-hosted instances, also set `url = "https://your.gitlab.host"`

---

## Interface Overview

```
 gitdeck | gitdeck / ⎇ main a7e7cc7 / feat: redesign TUI header and status bar
────────────────────────────────────────────────────────────
 PIPELINES [active]
> ● main  a7e7cc7  "feat: redesign TUI header"  waabox   2m
  ✓ main  f457e1f  "docs: fix TUI example"      waabox  45s
  ✓ main  92cdde9  "chore: ignore .DS_Store"    waabox   1m

 JOBS
  ✓ build    12s
  ✓ test     38s
  ● lint      3s

────────────────────────────────────────────────────────────
#22285124958 by Emiliano Arango (waabox)
────────────────────────────────────────────────────────────
 ↑/↓: navigate   tab: switch panel   enter: select/expand   ctrl+r: refresh   r: rerun   x: cancel   q: quit
```

**Header** — shows the repo name, current branch with ⎇ symbol, short commit SHA, and first line of the commit message.

**PIPELINES panel** — lists recent pipeline runs with status icon, branch, SHA, commit message, author, and duration. Auto-refreshes every 5 seconds when a pipeline is running, 30 seconds otherwise.

**JOBS panel** — shows the jobs for the selected pipeline. Press `Enter` on a job to expand its individual steps inline. Press `Tab` to move focus here, then `l` to view logs.

**Status bar** — shows the selected pipeline ID and author, framed by separators.

**Footer** — context-aware keyboard hints. Changes when the jobs panel is focused to show `l: logs`.

### Status icons

| Icon | Meaning   |
|------|-----------|
| `●`  | Running   |
| `✓`  | Success   |
| `✗`  | Failed    |
| `○`  | Pending   |
| `⊘`  | Cancelled |

---

## Keyboard Shortcuts

### Global

| Key            | Action                                       |
|----------------|----------------------------------------------|
| `Tab`          | Switch focus between Pipelines and Jobs      |
| `↑` / `↓`      | Navigate items in the focused panel          |
| `Enter`        | Select pipeline / expand job steps           |
| `ctrl+r`       | Force refresh pipelines                      |
| `r`            | Re-run selected pipeline (asks confirmation) |
| `x`            | Cancel selected pipeline (asks confirmation) |
| `Esc`          | Return focus to pipelines panel              |
| `q` / `Ctrl+C` | Quit                                         |

### Jobs panel (when focused)

| Key | Action                                |
|-----|---------------------------------------|
| `l` | Open full log viewer for selected job |

### Log viewer

| Key             | Action                   |
|-----------------|--------------------------|
| `↑` / `↓`       | Scroll one line          |
| `PgUp` / `PgDn` | Scroll one page          |
| `g`             | Jump to top              |
| `G`             | Jump to bottom           |
| `Esc`           | Close and return to jobs |

---

## Log Viewer

Press `l` while the **JOBS panel is focused** and a job is selected to open the full log output in a fullscreen scrollable panel.

```
 gitdeck  /  gitdeck  [logs] build
────────────────────────────────────────────────────────────
Run actions/checkout@v4
  with:
    repository: waabox/gitdeck
...
────────────────────────────────────────────────────────────
 ↑/↓: scroll   PgUp/PgDn: page   g/G: top/bottom   esc: back
```

Press `Esc` to return to the main view.

---

## Environment Variables

| Variable       | Description                                                         |
|----------------|---------------------------------------------------------------------|
| `GITHUB_TOKEN` | GitHub personal access token or OAuth token. Overrides config file. |
| `GITLAB_TOKEN` | GitLab personal access token or OAuth token. Overrides config file. |
| `GITLAB_URL`   | GitLab instance base URL (for self-hosted). Overrides config file.  |
