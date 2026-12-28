# JMS for Windows

[繁體中文](README.md) · English

JMS is a Jellyfin player for Windows x64. Connect to your Jellyfin server to search your library, play videos, and switch audio and subtitle tracks. If you link Seerr or Jellyseerr, you can also request media, follow your requests, and report issues from the app.

## Download and install

| Release | Choose it for |
| --- | --- |
| [Download the stable release][stable] | Everyday use. GitHub’s Latest page opens the newest stable Windows release. |
| [Download the .87 prerelease][preview] | Explore viewing trends or filter the weekly schedule for episodes you can watch. See [all releases][releases] for other builds. |

1. Expand **Assets** on the release page. Download the installer ending in `-x64-setup.exe` and the `SHA256SUMS.txt` file from the same release. Both stable `.58+67` and prerelease `.87+98` ship a Setup installer and require Windows x64 build 17763 or later. Some older releases also include a portable ZIP.
2. The installer is unsigned, so Windows SmartScreen may show an unknown-publisher warning. Open PowerShell in your download folder and run the command below. Compare the hash with the SHA-256 listed for the same filename, then run the installer if they match.
3. Open JMS, enter your Jellyfin server address, and sign in with your account on that server.

```powershell
Get-FileHash .\JMS-Windows-*-x64-setup.exe -Algorithm SHA256
```

If JMS is already installed, open **Settings → About → Check for updates**. Enable **Receive pre-releases** to include test versions. By default, JMS only notifies you about updates.

In .87, if the first 20 entries are all previews, JMS also checks the repository’s designated stable release. For older clients that show no stable version, the [stable release page][stable] offers .58+67.

## What’s new in .87

In your 2026 recap, switch between daily, weekly and monthly trends. Select a bar to see the dates and estimated viewing time, or use the date picker to go straight to a day. Each Jellyfin item counts once, using its last play date and runtime or resume position.

Open the date range in Following to pick a day or see the full week. Filter episodes by availability or resume progress. Large libraries load posters on demand, and playlists keep your selection even when a song appears twice.

### Playback controls

Turn on ambient lighting in **Settings → Player** and the glow follows the video automatically. There is no interval to set. You can adjust the intensity and spread, or turn off **Top and bottom ambient light** to keep just the side glow.

If the server has no intro marker, JMS looks for chapter names such as OP or Opening and checks when the next chapter starts. Choose **Skip Intro** to jump ahead or **Keep watching** to dismiss the prompt. You always decide whether to skip an intro identified from chapters.

### More playback features

Use scene bookmarks in the player menu to save a moment with a note and jump back to it. Bookmarks and device performance settings stay local.

Enable **Sync across devices** on each device to share follows, rewatch progress and enabled series track preferences through Jellyfin. This feature is off by default.

Select the bell on a series page to follow new episodes. If subtitles are out of sync, select the line you just heard in the subtitle offset menu. This requires online access to text subtitles. You can also enable per-series audio and subtitle preferences in player settings.

With automatic checks enabled, go to **Settings → About** and turn on **Automatically download updates**. JMS downloads and verifies the installer while the app is idle in the foreground on Wi-Fi or Ethernet. Starting playback, joining SyncPlay or switching apps interrupts the automatic download. JMS asks before installing.

Leave the option off if you use metered Wi-Fi. Your choice of stable or prerelease updates stays the same.

## Diagnostic reports

After your administrator updates the diagnostics receiver, enable basic reports in **Settings → About** to opt in to **extended diagnostics**. These reports help identify sluggish screens, buffering, dropped frames, and SyncPlay timing and reconnection issues.

Upgrading leaves extended diagnostics off. Reports exclude accounts, titles, room codes and device identifiers. You can switch back to basic reports or turn reporting off at any time. Changing your account or the receiver requires fresh consent.

## Playback across devices

- **Remote playback** lets you start a movie or episode on your PC from your phone. In Remote Control on Windows, enable “Allow this account to control this device” and keep JMS in the foreground. Sign in to the same account on your phone and choose “Play on another device” on the details page.
- **SyncPlay** lets you start a room from Home, join from the list or enter a six-digit code. The host can switch titles or start the next episode. The room panel shows how far ahead or behind you are.

## Everyday features

- **Rewatch** a series or season from its details page. Next Up includes episodes you already watched, and your original watched status stays intact. Progress is specific to the device, server and account.
- **Requests** connect to a verified Seerr service when you sign in to JMS. If a session expires and cannot be restored, check the server before signing in again.
- **Navigation** keeps keyboard support across the redesigned home screen, details and player. Open the guide from Settings or More and report issues from About.

## Playback and subtitles

During playback, you can switch audio tracks, adjust subtitle timing, or turn on ambient lighting or a sleep timer. The MPV player can remember separate offsets for primary and secondary subtitles. JMS restores an offset when the same account plays the same edition and selects the same subtitle track again.

![JMS .44 Web library home at desktop width][home]

This screenshot shows the older .44 interface with demo media. See the [screenshot gallery and credits][gallery] for more views.

## Source and license

This repository contains Windows release records. For the full app source for a specific version, download `JMS-Windows-…-source.zip` from its **Assets**. GitHub’s automatic **Source code** archives contain a snapshot of this release repository. The same release also includes the corresponding source and licensing materials for native dependencies.

JMS is based on [Fladder][upstream], retains the [GPLv3][license] license and maintains its own releases and update channels. The shared app source and Android builds are in [JMS-Android][app]. Linux builds are in [JMS-Linux][linux].

[stable]: https://github.com/jim608/JMS-Desktop/releases/latest
[releases]: https://github.com/jim608/JMS-Desktop/releases
[preview]: https://github.com/jim608/JMS-Desktop/releases/tag/v0.12.1-jms.87%2B98
[app]: https://github.com/jim608/JMS-Android/tree/jms
[linux]: https://github.com/jim608/JMS-Linux
[upstream]: https://github.com/DonutWare/Fladder
[license]: https://github.com/jim608/JMS-Android/blob/jms/LICENSE
[home]: https://raw.githubusercontent.com/jim608/JMS-Android/5a26ee3e80b05a6b49b13e3f34baf8c650b294fd/docs/images/jms-desktop-home.png
[gallery]: https://github.com/jim608/JMS-Android/blob/5a26ee3e80b05a6b49b13e3f34baf8c650b294fd/docs/images/README.md
