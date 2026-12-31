# scopethrift

A Claude Code skill that aims to cut token usage on coding tasks without skipping tests or review.

It sizes each task first, reads only the code it needs, keeps test output short, limits subagents, and stops failed fix loops early. A fixed quality floor always wins over saving tokens.

## Install

```bash
git clone https://github.com/aSrivastaava/scopethrift.git ~/.claude/skills/scopethrift
```

Start a new Claude Code session, then type `/scopethrift` before your task.

## With Superpowers

Add this line to your project's `CLAUDE.md`:

```
Use scopethrift to decide how much of the Superpowers workflow to run.
```

## Status

Savings have not been benchmarked yet. To check it on your own work, build two similar features, one with the skill and one without, and compare them in `/usage`.
