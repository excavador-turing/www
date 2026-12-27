# AGENTS.md

Short rules for AI agents. People follow the same rules. If this page and the documents disagree, the
documents win; then correct this page.

## What this is

www is the source of [turingpi.xyz](https://turingpi.xyz): guides, features, known faults, news and the changelogs.

The full rules are in [BMC-Firmware](https://github.com/excavador-turing/BMC-Firmware/blob/hive/AGENTS.md).
They hold here too. Problems and ideas go to its issues and discussions.

## Check

`devbox run -- just check`, as one command. Its parts build into the same folder, so do not run two at once.

## How a change lands

- A pull request against `main`. **A merge publishes the site.**
- The changelog pages, the roadmap and the numbers are generated: change the source, then `just refresh`. A robot
  commits to `main` when the sources move, so bring a branch up to date before it is merged.
- Name a version only after its release exists. Every number needs its source or the date it was measured.
- The readers want to repair or use one board. Simple words, and no advertising for other projects.
