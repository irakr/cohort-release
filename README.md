# Cohort

Every machine, from anywhere. Shared safely.

Cohort puts your machines, their files, logs and events, and your Google
Drive in one place you reach from any device. When you work with other
people, you share exactly what they need, masked on your own machine
before anything leaves it, for as long as you say. Your AI agents work on
the same things, with only the access you give them.

**Website and docs: [riglabs.space](https://riglabs.space)**

## About this repository

This repository is the download channel. Development happens elsewhere;
nothing here is source code.

## Download

**[Latest release](../../releases/latest)**

| Platform | File | Notes |
|----------|------|-------|
| macOS | `Cohort_<version>_universal.dmg` | Intel and Apple Silicon, macOS 11 or later. |
| macOS | `Cohort_<version>_universal.zip` | The same app, zipped, for scripted installs. |
| Windows | `Cohort_<version>_x64-setup.exe` | Windows 10 or 11. Installs for you alone, no administrator prompt. |
| Linux | `Cohort_<version>_amd64.deb` | Intel and AMD, Ubuntu 22.04 or later, and Debian. |
| Linux | `Cohort_<version>_arm64.deb` | ARM, Ubuntu 22.04 or later, and Debian. |
| CLI | `cohort-cli_<version>_<system>.tar.gz` or `.zip` | The `cohort` command alone, for a server; the install line below fetches it. |
| CLI | `install.sh`, `install.ps1` | The one-line install below. |
| Hub | `cohort-hub_<version>_linux-x86_64.tar.gz` | Only if you run your own hub. |
| Web app | `cohort-web_<version>.tar.gz` | Only if you run your own hub. |
| All | `SHA256SUMS` | Checksums for every file above. |

## Install

The desktop app on a computer you use: download it above, open it and
sign in.

A server, or any machine from a terminal: one line installs the `cohort`
command, signs the machine in by a link you approve on any device of
yours, and serves it from boot until you stop it.

    curl -fsSL https://riglabs.space/install.sh | sh

On Windows, in PowerShell:

    irm https://riglabs.space/install.ps1 | iex

Every step, each platform's first-run notes and checking a download:
[riglabs.space/docs/install](https://riglabs.space/docs/install/).

## Reporting a problem

Say which platform and which version, and attach the log for the run that
went wrong. The app writes to `<OS config dir>/cohort/logs/app.log`:

| OS | Path |
|----|------|
| macOS | `~/Library/Application Support/cohort/logs/` |
| Linux | `~/.config/cohort/logs/` |
| Windows | `%APPDATA%\cohort\logs\` |

The log is started afresh on every launch, so it covers exactly one run:
copy it aside before restarting.

## Running your own hub

The apps talk to Cohort's hub out of the box. To run your own, unpack the
hub tarball on a Linux machine and run its setup script:

    tar -xzf cohort-hub_<version>_linux-x86_64.tar.gz
    cd cohort-hub_<version>_linux-x86_64
    sudo ./setup-and-host-cohort-hub.sh

The guide: [riglabs.space/docs/hosting/hub](https://riglabs.space/docs/hosting/hub/),
and for the web app beside it
[riglabs.space/docs/hosting/web-app](https://riglabs.space/docs/hosting/web-app/).
