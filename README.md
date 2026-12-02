# Omnivibe

Omnivibe is a native macOS app for running several AI coding agents side by side on one board per project. Each
project gets a board with agent consoles, terminals, notes, diagrams, documents and web tiles. Orchestrator cards
command the agents wired to them, and a Skill Manager installs agent skills across every agent and repo.

Omnivibe has no server and no account. It runs the agent command-line tools you already use (Claude Code, Codex,
Gemini CLI, Grok, OpenCode, Hermes) with your own sign-ins.

This repository holds the downloads only. The source is not public.

## Download

Get the latest zip from [Releases](../../releases), unzip it, and move `Omnivibe.app` to Applications.

**Requirements:** macOS 14 or later on Apple silicon, and at least one supported agent command-line tool installed.

Alpha and beta builds are marked as pre-releases. Expect rough edges, and back up anything important before you point
Omnivibe at a real repository.

## Checking a download

Each release lists the SHA-256 of its zip. In Terminal: `shasum -a 256 Omnivibe-*.zip`

## Terms

Omnivibe is free to download and use under the terms in [LICENSE](LICENSE). Agent names and logos shown in the app
belong to their owners.
