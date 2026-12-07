<div align="center">

<a href="https://noctae.app"><img src="https://noctae.app/icon-192.png" alt="Noctae" width="96" height="96"></a>

# Noctae

**Your JavaScript repos, safe and up to date.**<br>
Checked on your Mac, before the pull request.

<a href="https://github.com/noctae-app/noctae/releases/latest/download/Noctae.dmg"><img src="https://img.shields.io/badge/Download_for_macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"></a>

[Website](https://noctae.app) · [Documentation](https://noctae.app/docs) · [Install guide](https://noctae.app/install) · [Changelog](https://noctae.app/changelog)

<br>

<img src="https://noctae.app/product/overview-en.webp" alt="The Noctae overview: vulnerabilities, updates and packages to propagate across several projects" width="900">

</div>

<br>

Noctae lives in your macOS menu bar and watches every JavaScript and TypeScript project on your machine. It finds the vulnerabilities and outdated dependencies, fixes them with your own checks and your AI, and ships your releases.

## What it does

<table>
<tr>
<td width="50%" valign="top">

### Vulnerabilities, the signal first

High and critical vulnerabilities, in production, with a fix available come first. The rest waits with its reason. One click prepares the fix in an isolated worktree: your checkout never moves.

</td>
<td width="50%" valign="top">

<img src="https://noctae.app/product/flaws-en.webp" alt="Vulnerabilities in Noctae: the affected packages, their severity, the version that fixes them">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://noctae.app/product/run-en.webp" alt="A finished update run in Noctae, with its checks before and after">

</td>
<td width="50%" valign="top">

### Updates checked before the pull request

Install, lint, types and tests run before and after the update. When a batch breaks, bisection finds the culprit and keeps the rest. You get one pull request that already passed your checks.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Releases you can see coming

The next version and why, the changelog as it will read, then one gesture through the real mechanism of the project. Powered by [relizy](https://relizy.dev).

</td>
<td width="50%" valign="top">

<img src="https://noctae.app/product/release-en.webp" alt="The release tab of a project in Noctae">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://noctae.app/product/popover-en.webp" alt="The Noctae popover in the macOS menu bar">

</td>
<td width="50%" valign="top">

### Always one glance away

The menu bar icon tells you when something needs you. The popover shows what to handle first, across all your projects.

</td>
</tr>
</table>

## Your code never leaves your Mac

Noctae has no server that reads your code. Audits compare your lockfiles with a local copy of the public advisories. Git, registries and AI are reached with your own credentials, and your tokens stay in the macOS keychain.

What does leave, and only that:

- **Anonymous errors and usage**, to fix what breaks: counts and error types, never a repository, package, branch, path, code or secret. On by default, off in **Settings › Privacy**.
- **The license check**, for Pro: your key and an anonymous fingerprint of your Mac.
- **A bug report**, only when you send one, after you have read what it contains.

## In your CI too

```bash
npx noctae check
```

Free and without an account: it prints the report in the job and comments the pull request on GitHub, or the merge request on GitLab. See the [CLI documentation](https://noctae.app/docs/cli).

## Install

1. [Download Noctae](https://github.com/noctae-app/noctae/releases/latest/download/Noctae.dmg) and drag it into Applications.
2. Noctae is not notarized by Apple yet, so macOS blocks the downloaded copy. The [install guide](https://noctae.app/install) gives the one command that unblocks it.
3. The app then updates itself. You can turn this off in Settings.

Requires a Mac with Apple silicon. Free for personal and open source work: see [the plans](https://noctae.app/pricing).

## About this repository

This repository publishes the releases of Noctae: the app, its update archive and its release notes. The source code of the app is private.

To report a bug, use **Help › Report a Bug…** in the app: it attaches what we need to understand it, and you choose what it includes.
