# Document Deadline & Change Tracker

Compare two Markdown notices with cited lines and flag ambiguous deadlines, missing time zones and unconfirmed replacements.

This repository distributes one skill from [AI Workflow Verification Skills](https://github.com/monu-singh786/ai-workflow-verification-skills). Development, releases and [issue tracking](https://github.com/monu-singh786/ai-workflow-verification-skills/issues) are shared with the collection. The package matches the [original source](https://github.com/monu-singh786/ai-workflow-verification-skills/tree/3edcc0f6c15ee266cb5b4591ff29df4b922bb784/skills/document-deadline-change-tracker) and [collection release](https://github.com/monu-singh786/ai-workflow-verification-skills/releases/tag/v0.1.0-rc.1) byte for byte.

## Install v0.1.0-rc.1

1. Download [document-deadline-change-tracker-0.1.0-rc.1.zip](https://github.com/monu-singh786/document-deadline-change-tracker/releases/download/v0.1.0-rc.1/document-deadline-change-tracker-0.1.0-rc.1.zip) and [SHA256SUMS](https://github.com/monu-singh786/document-deadline-change-tracker/releases/download/v0.1.0-rc.1/SHA256SUMS) from the [pre-release](https://github.com/monu-singh786/document-deadline-change-tracker/releases/tag/v0.1.0-rc.1) into a fresh directory. This checksum file contains the corresponding line from the collection.
2. In that directory run `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux. Compare with the [collection checksums](https://github.com/monu-singh786/ai-workflow-verification-skills/releases/download/v0.1.0-rc.1/SHA256SUMS). Extract the verified ZIP into an empty folder.
3. From the extracted `document-deadline-change-tracker` folder, run the example below with Python 3.10 or later. No third-party packages are needed.
4. To use it in Codex, copy the entire named folder under your client's skill root, such as `~/.agents/skills`, only if the skill is absent. Skip this step if you already installed it from the collection. In a fresh turn, invoke `$document-deadline-change-tracker`.

## Try the synthetic example

A revised notice moves the poster deadline and adds a separate abstract date. Determine which date has an explicit replacement and which still needs clarification.

```sh
python3 -B -m unittest discover -s tests -v
cd assets
python3 -B ../scripts/check.py example.json
```

The poster deadline has an explicit replacement. The new abstract date needs review. Exit 1. An exit code of 1 signals a review finding. Exit 2 signals invalid input or an operation failure.

## What to check yourself

A missing date does not prove cancellation. Precise time checks require the documented ISO format and offset. Review the headings, quotes and replacement authority yourself. No calendar events are created.

See the [workflow](SKILL.md), [quick start and troubleshooting](references/quick-start.md), [privacy and security guidance](SECURITY.md) and [contribution guide](CONTRIBUTING.md). Distributed under the [MIT license](LICENSE).
