# Contributing to arizona_watcher_fs

How to report a bug, request a feature and submit your changes is in the
[contributing guide of arizona-framework](https://github.com/arizona-framework/.github/blob/main/CONTRIBUTING.md).
This page has what is special here.

## Setup

See `.tool-versions` for the required Erlang/OTP and rebar3 versions
(install via [mise](https://mise.jdx.dev/) or
[asdf](https://asdf-vm.com/)).

The integration tests watch a real directory, so on Linux they need
`inotifywait` (the `inotify-tools` package on Debian, Ubuntu and Arch).

```bash
git clone https://github.com/arizona-framework/arizona_watcher_fs.git
cd arizona_watcher_fs
rebar3 compile
```

## Workflow

One command covers day-to-day development:

- **`rebar3 precommit`** -- run before every commit and before pushing.
  Checks the formatting, compiles, runs xref, hank and dialyzer, builds the
  docs, runs the Common Test suites with cover, and fails if line coverage drops below
  100 %. CI runs the same command.

See `rebar.config` for the full alias list.
