<img src="screenshots/icon.png" alt="" width="96" align="left">

# Microspace

**English** · [Español](README.es.md)

**See what fills your Mac's disks and free up space safely, from the menu bar.**
Free, no ads, no subscriptions.

![Microspace in dark and light mode](screenshots/panel-en.png)

## Install

Requirements: **macOS 13 or later**, on Apple Silicon or Intel. Apple Intelligence features need
macOS 26 with Apple Intelligence on.

**With Homebrew (recommended)**

```bash
brew install --cask NightSpec/tap/microspace
```

**Direct download:** get `Microspace-x.y.dmg` from the [latest release](../../releases/latest),
open it and drag **Microspace** to *Applications*.

### First launch

1. **Open it.** macOS will say it can't verify the developer (see
   [why](#why-macos-warns-on-first-launch)). Go to **System Settings → Privacy & Security** and
   click **Open Anyway**, near the bottom (Homebrew prints this too). Shortcut to that screen:
   `open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension"`

   ![Privacy & Security: Open Anyway](screenshots/open-anyway-en.png)
2. **Allow Full Disk Access** (recommended). Without it macOS hides Mail, Safari, the Trash and
   other apps' data from Microspace, and the figures come out short. Click **Grant Full Disk
   Access** in Microspace, or go to **System Settings → Privacy & Security → Full Disk Access**
   and turn on Microspace. Shortcut:
   `open "x-apple.systempreferences:com.apple.preference.security?Privacy_AllFiles"`

   ![Privacy & Security: Full Disk Access](screenshots/full-disk-access-en.png)

Microspace scans when it opens. Nothing is removed until you confirm a list.

> [!NOTE]
> **This warning will go away.** In the future Microspace will move to an official Apple Developer
> license, signed and notarized by Apple. Right now the project doesn't have enough support to
> cover it ([more](#why-macos-warns-on-first-launch)).

> [!WARNING]
> **Use at your own risk.** Microspace removes files you choose. Everything goes to the Trash by
> default and every removal shows the full list first (see [Safety](#safety)), but it has only
> been tested on the Macs in [Tested on](#tested-on). It is provided **as is, without warranty of
> any kind**: the author is not liable for any data loss or damage resulting from its use. Keep
> backups (Time Machine) and, if in doubt, leave things in the Trash.

## What it does

- **How much space is left**, always in the menu bar, for the startup disk and every connected
  drive, disk image and network volume.
- **Free up space** in places that fill up by themselves: Xcode, simulators, project
  dependencies, AI models, npm, pnpm, Gradle, Cargo, app caches, logs, installers in Downloads…
  Each one says what it is and whether it's safe.
- **What fills the disk**: macOS, apps, your folder, other users, system data and what's left
  unidentified. Click any part to explore it folder by folder.
- **Deeper look at a folder**: kinds of files, big files not opened in over a year and exact
  duplicates.
- **The Trash on every disk**: where each thing came from, put it back, or delete only what you
  pick.
- **Apple Intelligence on your Mac** (macOS 26): rest the pointer on any file or folder and it tells
  you what it is; plus a folder summary and a review of the Trash. On device only.
- **History** of what you freed, patterns that keep coming back, and optional low-space and
  big-Trash notifications.
- English and Spanish, light and dark mode, open at login.

![Microspace window: overview](screenshots/window-en-dark.png)

## Safety

Microspace is built so that **nothing goes without you seeing it first**:

- Everything goes to the **Trash** by default. Deleting for good is a separate action: it needs
  the "I understand this can't be undone" box ticked, and **Cancel** is always the default button.
- Every confirmation **lists every item**, and only what it lists is removed. If a file changes
  after it was scanned, it is left alone until you scan it again.
- It **never removes** a folder that holds something protected (a Photos library, the app itself,
  another disk), and never lists macOS's own data, updates in progress or security software.
  While measuring it never follows links or crosses into another disk.
- **Locked folders** are measured but never removed.
- One copy of each group of **duplicates always stays**, checked byte for byte right before
  removing.
- Simulators are removed by Xcode's own command (`simctl`), never by deleting their folders.
- **Put back** returns a file only to the exact place Microspace moved it from, and never
  overwrites anything.
- What Apple Intelligence says **never selects** anything or makes anything easier to remove.

<img src="screenshots/confirm-en-dark.png" alt="Confirmation before deleting for good" width="480">

## A closer look

### Free up space

Pick what goes and see the total. Items marked **safe** are recreated by themselves; **review**
items are never selected for you.

<img src="screenshots/cleanup-en-dark.png" alt="Free up space" width="720">

Simulators have their own button and warning, because Xcode deletes them for good:

<img src="screenshots/simulators-en-dark.png" alt="Simulators removed with simctl" width="720">

If something **can't be removed**, Microspace says why and what to do: Full Disk Access, unlock it
in Finder, or your administrator password for files in your folder that root owns (the full list
is shown again).

<img src="screenshots/problems-en-dark.png" alt="Items that couldn't be removed, with what to do" width="720">

### Live progress

A bar per rule, part and folder while they are measured, and removals you can follow from the
menu bar.

<img src="screenshots/scanning-en-dark.png" alt="Live progress while scanning" width="720">

<img src="screenshots/tasks-en-dark.png" alt="Removals in progress in the menu bar panel" width="300">

### Explore

Any folder, sorted by size, with Quick Look, Finder and Terminal. Microspace knows what things are
(apps' data, caches, builds, Python environments, AI tools and their models…), marks a guess as
"Possibly", and shows exactly where it has no access and why. Other users' and system folders can
be measured with your administrator password (read-only).

<img src="screenshots/explore-en-dark.png" alt="Explore a folder" width="720">

### What each thing is

Rest the pointer on a file, a folder or a cleanup group and a card appears right below it, with no
click: Apple Intelligence tells you what it is, whether it comes back by itself and how risky it is
to delete. It's prepared on your Mac and selects nothing for you. You can turn it off in *Settings*.

<img src="screenshots/card-en-dark.png" alt="Card of an installer, explained by Apple Intelligence" width="300">

### Deeper look at a folder

What kinds of files fill it, big files not opened in over a year, and exact duplicates compared
byte for byte on your Mac. You pick what goes.

<img src="screenshots/kinds-en-dark.png" alt="What kinds of files fill a folder" width="720">

<p>
  <img src="screenshots/forgotten-en-dark.png" alt="Big files not opened in over a year" width="420">
  <img src="screenshots/copies-en-dark.png" alt="Exact duplicates" width="420">
</p>

### The Trash

What's in it on every disk, how big, where each thing came from and how long ago. Put back what
Microspace moved, delete a selection, delete only what Microspace moved, or empty it all.

<img src="screenshots/trash-en-dark.png" alt="The Trash, with a review by Apple Intelligence" width="720">

### Disks

<img src="screenshots/disks-en-dark.png" alt="Disks" width="720">

### History

What you freed (only what was really deleted; what went to the Trash is shown apart), what comes
back every few weeks, and an export to CSV.

<img src="screenshots/history-en-dark.png" alt="History and patterns" width="720">

### Settings

<img src="screenshots/settings-en-dark.png" alt="Settings" width="720">

## Tested on

| Mac | Chip | macOS | Status |
|---|---|---|---|
| Mac Studio (2023) · `Mac14,13` | M2 Max | 27.2 | ✅ Tested |
| MacBook Air 15" (M4, 2025) · `Mac16,13` | M4 | 26.6 | ✅ Tested |
| Other Apple Silicon Macs (M1–M5) | — | 13 or later | ⚠️ Untested |
| Intel Macs | — | 13 or later | ⚠️ Untested (the app runs on Intel too) |

**Tried it on another Mac?** Please tell us in [Issues](../../issues) with the model, chip and
macOS version, and I'll add it to the table.

## Update

**Microspace updates itself.** When a new version is out it downloads it, checks that it is
signed by us (anything else is refused), replaces the app and reopens it in a few seconds. Turn
off **Install them automatically** in *Settings → Updates* to do it with the button in the notice
instead.

The app checks when it opens and every 15 minutes. You can turn that off with **Check for updates
automatically** and check by hand anytime with **Check now**.

With Homebrew:

```bash
brew trust NightSpec/tap
brew upgrade --cask microspace
```

`brew trust` is needed once per Mac: Homebrew 7 doesn't update apps from taps you haven't
trusted. Or download the new `.dmg` and drag Microspace to *Applications* again.

## Uninstall

1. Quit Microspace (the power button at the top of the panel, or ⌘Q). What it moved to the Trash stays there until you empty it.
2. `brew uninstall --cask microspace`, or drag Microspace to the Trash.
3. Optional, to remove its history and settings too:

   ```bash
   rm -rf ~/Library/Application\ Support/Microspace
   defaults delete com.microspace.app
   ```

## Why macOS warns on first launch

Microspace is a free personal project. For now it is signed with its own certificate and is **not
notarized by Apple**, because that needs a paid Apple Developer account. That's why macOS asks
you to click "Open Anyway" the first time.

**The plan:** in the future we'll switch to an **official Apple Developer license** to sign and
notarize the app, so it opens without warnings. Right now Microspace doesn't have enough support
to pay for it; as support grows, that's the first thing it will go to, along with new
improvements. If you'd like to help make that happen, see [Support](#support).

## Privacy

Microspace **collects no usage data** and sends nothing about your files anywhere. Everything is
measured on your Mac. It connects to the internet only for this:

- **Checking this repository for a new version** (when the app opens and every 15 minutes) and,
  when there is one, downloading it from this repository's release. It sends nothing about you or
  your Mac. You can turn it off in *Settings → Updates*.
- **Reading the list of withdrawn versions** (`blocked-versions.json` in this repository) when the
  app, its panel or its window opens, even with update checks off (from version 0.3.0). If your version has a
  serious bug and was withdrawn, Microspace stops scanning and removing and only offers the update. It sends nothing about
  you or your Mac.
- **Error reports, only if you agree** (from version 0.2.0). Microspace asks once, after its
  first scan; off by default, and you can change it anytime with **Send error reports** in
  *Settings* or at the bottom of the panel.

### Error reports and Sentry

We use [Sentry](https://sentry.io), a service for finding bugs, to learn when Microspace fails on
someone's Mac and fix it. Reports are stored on Sentry's servers in the EU and only we can see
them. They hold **bug data only**, nothing about you or your disks:

| Sent | Never sent |
|---|---|
| What failed: a crash (its report, with your user folder removed), the kind of item that couldn't be removed and how many, a failed administrator removal, an Apple Intelligence question with no answer. And **once per Mac**, that Microspace works there (with whether it has Full Disk Access and Apple Intelligence) | Your name, email or user name |
| Microspace and macOS versions, and how Microspace was installed (Homebrew or disk image) | Your IP address or location (Sentry is set not to store them) |
| Mac model and chip (e.g. `Mac16,13`, M4) and the app language | Serial number or any ID for your Mac or for you |
| | Paths, file or folder names, sizes, or anything on your disks |

No usage statistics and no tracking: apart from those "works on this Mac" notes, if nothing
fails, nothing is sent. At most 20 reports a day, and the same problem once a day.

### Report a problem

Something not working? Press **Report a problem** in *Settings* or at the bottom of the panel and
tell us what happened. It reaches us through Sentry with the same Mac details as an error report,
plus your email only if you write it (so we can reply). No GitHub account needed, and it doesn't
depend on the error reports switch: it's sent only when you press **Send**. If you prefer a
public report, **Open on GitHub** fills in a new
[issue](https://github.com/NightSpec/microspace-app/issues) for you.

**Apple Intelligence** runs on your Mac, when you rest the pointer on something or ask. It gets names, kinds, sizes, dates,
the folder each thing came from (written with `~`) and your own habits counted on this Mac, never
file contents. Answers are kept only on this Mac.

Your **history** and what Microspace learns from it stay on your Mac
(`~/Library/Application Support/Microspace`). No account, no tracking.

## Support

If you find it useful, you can [buy me a coffee on Ko-fi](https://ko-fi.com/francocores) ♥
Every contribution brings the signed and notarized version closer.

## More from NightSpec

Microspace is made by **NightSpec**. Website: [nightspec.dev](https://nightspec.dev) · more apps:
[github.com/NightSpec](https://github.com/NightSpec). Both are also in the panel and in Settings.

## Terms of use

- Microspace is **free** but **not open source**: the code is not public. This repository only
  holds the downloads.
- You may use it on as many Macs as you like. Selling it or distributing modified versions is
  not allowed.
- It is provided **as is, without warranty**, and you use it at your own risk (see the warning
  above).
- Microspace is not affiliated with or endorsed by Apple. Mac, macOS, Apple Silicon and Apple
  Intelligence are trademarks of Apple Inc.
