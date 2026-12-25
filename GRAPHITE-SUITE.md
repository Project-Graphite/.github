# The Graphite Suite

Beacon, Lattice, Slate, Duet and Strata are separate apps. Install one and it does its whole job
alone. Install two that fit together and you can switch the connection on. On a new install nothing
connects by itself, with one exception: Lattice has Beacon's engine built in, and uses the Beacon app
instead while that is open.

## What each app is for

| App | Its job | Connects to, when you switch it on |
| :--- | :--- | :--- |
| [Beacon](https://github.com/Project-Graphite/beacon) | Shows what your coding agents are doing and answers their requests | Nothing |
| [Lattice](https://github.com/Project-Graphite/lattice) | The window your coding agents work in, next to files, Git and the web. Beacon's engine is built in | Strata, Slate, Duet |
| [Slate](https://github.com/Project-Graphite/slate) | Your PC on an Android tablet or phone | Beacon, Lattice, Strata |
| [Duet](https://github.com/Project-Graphite/duet) | Your Android phone and your PC together | Beacon and Lattice, as **Agents on your phone** |
| [Strata](https://github.com/Project-Graphite/strata) | Your tasks, calendar, notes and files, on the web and on Android | Nothing. Other apps reach it with an access token |

## Two kinds of mods

**Suite mods** connect two Graphite apps. They are built into the app that shows them, everyone gets
them, and they are off until you switch them on.

**Personal mods** fit one person's setup, such as
[Stagehand](https://github.com/Project-Graphite/stagehand), Amr's app for Amr's own PC case. They are
off until you switch them on, too. A personal mod is a folder with a `mod.json`. It lives in its owner's
repository, you copy it into the app's `mods` folder, and the app knows nothing about it.

| App | What a personal mod can add |
| :--- | :--- |
| [Lattice](https://github.com/Project-Graphite/lattice/blob/main/docs/mods.md) | Web pages, commands, side panels, tables of agents that work together, places, and colours and size |
| [Slate](https://github.com/Project-Graphite/slate/blob/main/docs/mods.md) | Keys for an app on the PC, with voice commands and routine steps, and a player for Spotify |
| [Duet](https://github.com/Project-Graphite/duet/blob/main/docs/mods.md) | Keys for an app on the PC, on the phone's Home and in the PC's search |

To choose between them: if anyone who has both apps would want it, it is a suite mod. If it needs one
person's hardware, folders or habits, it is a personal mod.

## The rules

1. **Works alone.** With none of the other apps installed, every visible button does something.
2. **One entry for each other app.** It has its own switch on the app's mods page, and is never hidden
   inside a wider feature such as "Coding agents" or "Calendar". Two apps may share a switch when they do
   the same job there, as Beacon and Lattice do in Duet.
3. **Off at first.** A new install starts with the other apps off, and an existing install keeps its
   settings after an update. An app's own version of an idea, such as Beacon inside Lattice, is a normal
   feature and can be on.
4. **Off costs nothing.** No background checks, open connections, buttons or commands.
5. **Says where it stands.** Off, not installed, needs setting up, working or problem, in a plain
   sentence, with a link to get what is missing.
6. **Own data first.** If the app can do something itself, the other app only adds to it.
7. **No surprise names.** An error mentions another app only when its mod is on.
8. **Versioned connection.** The app that offers a connection documents it and sends a version number.
   Unknown values are ignored, and a mismatch says which app to update.
9. **Cleans up after itself only.** Uninstalling removes what the app added, and leaves anything another
   installed app still uses.
10. **Nothing needs a personal mod.** No app names one in its code, and no feature, button or text
    depends on it.

## How two apps on one PC connect

Beacon and Lattice offer the same kind of connection. A new app that offers one does the same:

1. The app writes a text file named `endpoint` in its data folder, `%LOCALAPPDATA%\<App>`, which an
   environment variable can move (`BEACON_HOME`, `LATTICE_DATA`). Line 1 is the name of a pipe that only
   the same Windows user can open. Line 2 is a token of 64 hexadecimal characters, new at every start.
   Line 3 is the version of the connection, a whole number, and a file without it means version 1.
2. The other app opens the pipe, waiting and trying again while it is busy. It sends 4 characters that
   name the app (`BCC1` for Beacon, `LAT1` for Lattice), the token, and one request as a line of JSON.
3. Every reply is a line of JSON with `ok`. When it is `false`, `error` is a sentence to show the user.
4. `subscribe` sends a complete picture now and another after every change.
5. The version goes up only when something is removed or changes its meaning. An app that finds a higher
   version than it knows stops there and says that it needs an update itself.

| App | What it offers |
| :--- | :--- |
| Beacon | [Sessions, waiting requests and answers](https://github.com/Project-Graphite/beacon/blob/main/docs/reference/connection.md) |
| Lattice | [Sessions, usage and limits, and starting and messaging a session](https://github.com/Project-Graphite/lattice/blob/main/docs/connection.md) |
| Strata | [A web API](https://github.com/Project-Graphite/strata/blob/main/docs/reference/api-stable.md), with an access token instead of a pipe |
| Stagehand | [A few local web addresses](https://github.com/Project-Graphite/stagehand/blob/main/docs/reference/local-http.md) without a token or a version, for personal mods only |

## Less is more

Before adding a setting, a feature or a dependency to one of these apps, ask who would change it, use it
or miss it. When the answer is nobody, choose one good value and leave it out.
