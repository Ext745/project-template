# <Project Name>

> <One-line description of what this does.>

**Maturity:** `experimental` · **Tested on:** <hardware / OS> · **Soak time:** 0 h. See [TESTING.md](TESTING.md)

## What it is

<Two or three sentences: the problem, and what this project does about it.>

## Supported targets

<One table, one column or row per board, device or platform. A repo with several parts is one project with one README. Delete if there is only one target.>

## What it fixes

<Each item: what a user of the original sees (the symptom), then what changed. Say what it is compared with. Delete if not applicable.>

## Features

<What it adds.>

## Reusable parts

<Code others can use on its own (drivers, libraries, tools, simulators), with its licence. Delete if none.>

## Status

Current state, what works, and what is untested: [STATUS.md](STATUS.md)

## Quickstart

```bash
# <clone / build / run: minimum steps to see it working>
```

## Tests

<Summary by duration and count (hours, cycles, runs, failures), no dates. Full record: [TESTING.md](TESTING.md)>

## Hardware

<Target hardware in one or two lines. Full details, hazards and regulatory notes: [docs/hardware.md](docs/hardware.md)>

## How this project is built

This project is **AI-led, human-directed, and tested on real hardware**. Everything is published, including dead ends and raw exploration, and every part is labelled honestly as verified, experimental, or abandoned.

- [Development approach](https://github.com/Ext745/.github/blob/main/APPROACH.md)
- [AI usage policy](https://github.com/Ext745/.github/blob/main/AI_POLICY.md)
- [Contributing](https://github.com/Ext745/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/Ext745/.github/blob/main/SECURITY.md) · [Support](https://github.com/Ext745/.github/blob/main/SUPPORT.md)

## Repository map

| Path | What's there |
|---|---|
| `GOAL.md` | Goal, constraints, non-goals, acceptance criteria |
| `STATUS.md` | Current state: what works, what's untested, what's broken |
| `TESTING.md` | Real-hardware test rigs and soak-test log |
| `CHANGELOG.md` | Releases and the soak runs that back them |
| `AGENTS.md` | Operating manual for AI agents (`CLAUDE.md` is a symlink to it) |
| `docs/origin.md` | Where the idea came from, prior art found |
| `docs/architecture.md` | Components and data flow |
| `docs/hardware.md` | Parts, pinouts, hazards, regulatory notes |
| `docs/decisions/` | Decision records: what was chosen and why |
| `lab/` | Raw exploration and abandoned attempts, **unverified** |
| `tests/` | Automated tests and soak-test evidence |
| `tools/` | Soak logger, personal-data scrubber, pre-publication check |

Before going public and before each release the docs get the [documentation review](https://github.com/Ext745/.github/blob/main/DOCS_REVIEW.md): this README says what the code does; how it was made is in the files above and in `docs/`.

## Roadmap

<The next few items, short. Full list: docs/roadmap.md if there is one. Mark what is a commitment and what is an idea.>

## License

[MIT](LICENSE), to the extent copyright applies; see the AI policy. Provided as-is with no warranty. Use at your own risk.

## Credits

<Upstream projects, datasheets, tools and people this builds on.>
