---
title: Side Projects
description: Personal projects I've built outside of work, from BreviKey, a secrets vault for AI agents, and Kuroko, a Microsoft Teams assistant, to a handwriting app for kids, a .NET commit-message generator and game prototypes.
---

# Side Projects

A collection of personal projects I've built outside of work.

## [BreviKey](https://brevikey.elvisbrevi.cl/)

Your secrets, for your AI agents. The feature I used most in Kuroko and agent-workflow, turned into its own app: an encrypted vault on your own server that stores API keys, tokens, passwords and environment variables, and lets your agents use them from any machine through an MCP server. Nothing to install on remote machines and no more pasting keys into a chat. Written in Rust, with a CLI, a desktop GUI and the MCP server, published on crates.io.

## [Kuroko](https://kuroko.elvisbrevi.cl/)

The Personal Teams Assistant: a Rust assistant for Microsoft Teams that answers as you, with your own identity, when someone messages you directly, mentions you in a group or asks in your personal chat. It answers only from the sources you authorize for each conversation (Git repositories, Azure DevOps activity and wikis), drafts with Codex, Claude Code or DeepSeek, verifies every link and sensitive value in code before sending, and holds back anything it cannot verify. Self-hosted and open source, it also keeps a daily record of your Azure DevOps tasks and implements work items with coding agents on your own computers. One Cargo package with a web interface, a CLI and an MCP server.

## [agent-workflow](https://github.com/elvisbrevi/agent-workflow)

Reusable AI agent skills and a CLI, `lz`, for planning and delivering software work: it turns a GitHub backlog or an Azure DevOps user story into verified deliveries. Works with OpenCode, Claude Code and Codex, and includes a desktop GUI.

## [vidcapture](https://vidcapture.elvisbrevi.cl/)

A Rust CLI that records your macOS screen and audio without leaving the terminal — no GUI, no project files, no export dialog. Stop a capture with one keypress or on a timer, split long sessions into independently playable segments, then pull a millisecond-precise range out of the result and burn in timed text labels, all from the same prompt. Shells out to ffmpeg and published on crates.io.

## [¡A escribir!](https://escribir.elvisbrevi.cl/)

A web app that teaches kids to write numbers, vowels, syllables and words by tracing them with a finger. Built for touch screens, it installs like an app on a phone or tablet and reads each word aloud.

## [yp](https://yp.elvisbrevi.cl/)

AI-Powered Git Commit and Azure DevOps Management Tool. A .NET global tool that analyzes staged changes and generates professional commit messages automatically, manages Azure DevOps tasks, and supports multiple AI providers (OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter).

## [Screenshot Saturday](https://ss.elvisbrevi.cl/)

A curated platform aggregating the best indie game screenshots from Reddit and Bluesky. Built for the gamedev community to discover and share creative work.

## [InfoCandidato](https://infocandidato.elvisbrevi.cl/)

A web application for exploring Chilean electoral data, providing detailed information about candidates and electoral districts for the 2025 elections.

## [Game Prototypes](https://elvisbrevi.itch.io/)

A collection of game prototypes and experiments created using various game engines. Explore experimental gameplay mechanics and creative coding projects.
