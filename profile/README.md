<div align="center">
  <img src="https://raw.githubusercontent.com/Project-Graphite/.github/main/profile/.images/banner.svg" alt="Project Graphite" width="100%">

  <p>
    <a href="https://project-graphite.com"><b>project-graphite.com</b></a> ·
    <a href="https://project-graphite.com/projects">Projects</a> ·
    <a href="https://project-graphite.com/members">Members</a> ·
    <a href="https://project-graphite.com/blog">Blog</a> ·
    <a href="https://project-graphite.com/changelog">Changelog</a> ·
    <a href="https://project-graphite.com/status">Status</a>
  </p>
</div>

Project Graphite is a small group of developers who build software in the open and keep it
running. Every project has its own repository and its own page on the
[hub](https://project-graphite.com), with a case study, screenshots, releases and live deploy
status. The web apps all ship the same way: a merged pull request builds an image, and the
platform rolls it out to one shared server.

## Live on the web

| Project | What it does | |
| :--- | :--- | :--- |
| [Strata](https://project-graphite.com/strata) | A personal workspace for tasks, agenda, notes, whiteboards, spending, subscriptions and files, with live co-editing and an Android app | [open](https://strata.project-graphite.com) · [source](https://github.com/Project-Graphite/strata) |
| [Graphite Tracker](https://project-graphite.com/graphite-tracker) | One library for what you watch, read and play: movies, television, anime, manga, manhwa and games | [open](https://graphite-tracker.project-graphite.com) · [source](https://github.com/Project-Graphite/graphite-tracker) |
| [Ma'at](https://project-graphite.com/maat) | A distributed online judge that runs untrusted C++ and Python in locked-down Docker sandboxes. By [Omar-Mohamed24](https://github.com/Omar-Mohamed24) | [open](https://maat.project-graphite.com) · [source](https://github.com/Project-Graphite/Maat) |
| [PixelPocket](https://project-graphite.com/pixelpocket) | Game Boy games in your browser, on a C++ emulator compiled to WebAssembly | [open](https://pixelpocket.project-graphite.com) · [source](https://github.com/Project-Graphite/pixelpocket) |
| [Digital to Physical](https://project-graphite.com/digital-to-physical) | Turns digital comic archives into print-ready PDFs, entirely in the browser | [open](https://digital-to-physical.project-graphite.com) · [source](https://github.com/Project-Graphite/digital-to-physical) |

## On your desktop

| Project | What it does | |
| :--- | :--- | :--- |
| [Beacon](https://project-graphite.com/beacon) | A Windows tray app and overlay that shows every running Claude Code, Codex and Antigravity session, and answers Claude Code from one place | [source](https://github.com/Project-Graphite/beacon) |
| [Duet](https://project-graphite.com/duet) | Your Android phone's screen, sound, camera, notifications, files and clipboard on your Windows PC | [source](https://github.com/Project-Graphite/duet) |
| [Stagehand](https://project-graphite.com/stagehand) | Runs a Lian Li case from the tray: synced lyrics on the case screen, plus its lights and screens | [source](https://github.com/Project-Graphite/stagehand) |
| [Windhawk mods](https://project-graphite.com/windhawk-mods) | Windows 11 taskbar mods: StackSwitch starts a whole working set in one click, TaskTune puts a media player in the taskbar | [source](https://github.com/Project-Graphite/windhawk-mods) |
| [dotagents](https://project-graphite.com/dotagents) | One set of rules and skills that Claude Code, Codex and Antigravity all read, rebuilt on any Windows machine | [source](https://github.com/Project-Graphite/dotagents) |
| scripts | Small single-file tools, such as Sonar Volume Guard for SteelSeries Sonar | [source](https://github.com/Project-Graphite/scripts) |

## How it runs

Every web project starts from [project-template](https://github.com/Project-Graphite/project-template),
which brings the shared CI and the compose setup. The [actions](https://github.com/Project-Graphite/actions)
repository holds the workflows that check, build and publish each image.
[platform](https://github.com/Project-Graphite/platform) decides where every project runs and
rolls out each new version. [Console](https://project-graphite.com/console)
([source](https://github.com/Project-Graphite/console)) is the web page members use to see
containers, logs and usage on the server, and [Graphite UI](https://project-graphite.com/graphite-ui)
([source](https://github.com/Project-Graphite/graphite-ui)) is the shared design system the web
apps are built with.

## Build with us

To add a project, read the [contributing guide](https://github.com/Project-Graphite/.github/blob/main/CONTRIBUTING.md).
