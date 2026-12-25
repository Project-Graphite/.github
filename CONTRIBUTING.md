# Contributing

Anyone can contribute. To improve a project, fork its repository and open a pull request. To join
with a project of your own, [leave us a message](https://project-graphite.com/messages) that says
what you'd like to build.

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

## The Graphite Suite

Beacon, Lattice, Slate, Duet and Strata fit together, and each works without the others. Before you
connect one Graphite app to another, or add a mod to one, read [the Graphite Suite](GRAPHITE-SUITE.md).
