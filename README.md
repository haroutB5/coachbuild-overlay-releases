# CoachBuild Overlay — releases

Built Windows installers for the **CoachBuild Overlay**, a League of Legends
skill-order overlay. This repository holds **binaries only** — the source lives
in a separate private repository.

**[Download the latest release »](https://github.com/haroutB5/coachbuild-overlay-releases/releases/latest)**

## What it does

Draws a highlight over your own champion's Q/W/E/R ability icons marking which
ability takes your next point. It reads Riot's local Live Client Data API
(`127.0.0.1:2999`) — your own champion level and your own ability ranks, both of
which are already on your own screen. It reads nothing about other players.

## Installing

Download `CoachBuild-Overlay-Setup-x.y.z.exe` from the latest release and run it.

- **Windows only.**
- The installer is **unsigned**, so SmartScreen will warn on first run — choose
  **More info → Run anyway**.
- It must be installed on **the same PC that runs League**. It reads a
  localhost-only API, so nothing about it works remotely.
- League's display mode must be **Borderless** or **Windowed**. An always-on-top
  window cannot draw over exclusive fullscreen.
- Once installed it **updates itself** — you should not need to download again.

## Not affiliated with Riot Games

CoachBuild isn't endorsed by Riot Games and doesn't reflect the views or opinions
of Riot Games or anyone officially involved in producing or managing Riot Games
properties. Riot Games and all associated properties are trademarks or registered
trademarks of Riot Games, Inc.
