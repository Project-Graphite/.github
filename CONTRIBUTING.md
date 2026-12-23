# Contributing

Each project lives in its own repository. Create it from
[project-template](https://github.com/Project-Graphite/project-template) with *Use this template*,
and name it in lowercase with hyphens: the name becomes its hostname, so `game-forge` is served at
`game-forge.project-graphite.com`.

Keep the whole project in that one repository, with each part in its own top-level folder. A folder
with a `Dockerfile` is a service, and CI builds and publishes it. Write a README that says what the
project is and how to run it.

To deploy a project, open a pull request in
[platform](https://github.com/Project-Graphite/platform) that adds `deploy/<slug>/`. The
[platform README](https://github.com/Project-Graphite/platform#readme) shows what goes in it, and the
[handbook](https://github.com/Project-Graphite/docs), which only members can open, covers the rest.
Secret values never go in a repository: ask an organisation owner to enter them in the console.

Pull request titles follow `type(scope): summary`, using one of `feat fix chore refactor docs test
ci perf revert style build`. Pull requests are squash-merged with the title as the commit message.

Your own project repository is yours to merge in. `platform`, `actions`, `project-template`, `docs`,
`.github` and `graphite-hub` take changes only through a pull request with one approval.

## Apps that fit together

Every Graphite app is its own thing, and anyone can install and use it without the others. An app may
connect to another one, and these rules keep that optional:

1. **Works alone.** With none of the other apps installed, every visible button does something.
2. **One entry for each other app.** It has its own switch on the app's mods page, and is never hidden
   inside a wider feature such as "Coding agents" or "Calendar".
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
10. **Stagehand is personal.** It is Amr's own app, open for anyone to adapt. Other apps may offer it as a
    mod that is off at first, and nothing may need it.
