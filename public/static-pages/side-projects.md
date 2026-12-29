---
title: Side Projects
description: Personal projects I've built outside of work, including BreviKey, a secrets vault for AI agents, BreviTeams, Microsoft Teams for AI agents, Kuroko, a Microsoft Teams assistant, Boceto, a sketchbook for your phone, Sprite Baker, a 3D to 2D sprite sheet tool, and a handwriting app for kids.
---

# Side Projects

A collection of personal projects I've built outside of work.

## [BreviKey](https://brevikey.elvisbrevi.cl/)

Your secrets, for your AI agents: an encrypted vault on your own server that stores API keys, tokens, passwords and environment variables, and lets your agents use them from any machine through an MCP server. Nothing to install on remote machines and no more pasting keys into a chat. It started as the feature I used most in Kuroko and agent-workflow (below), turned into its own app. Written in Rust, with a CLI, a desktop GUI and the MCP server, published on crates.io.

## [BreviTeams](https://breviteams.elvisbrevi.cl/)

Microsoft Teams, for your AI agents: your agents read, search and send Teams messages as you, from Claude, ChatGPT or any MCP client, only when you ask. Messages go out as styled cards, raw HTML or any Adaptive Card, with mentions, inline images, quotes and attachments. It runs on your own server with your own Entra app and offers only the tools that app's permissions allow, so nothing gets installed on remote machines and no third party sits between you and Microsoft. Like BreviKey, it grew out of Kuroko (below), keeping only its Teams reading and sending. Written in Rust, with a CLI and the MCP server.

## [Kuroko](https://github.com/elvisbrevi/kuroko)

The Personal Teams Assistant: a Rust assistant for Microsoft Teams that answers as you, with your own identity, when someone messages you directly, mentions you in a group or asks in your personal chat. It answers only from the sources you authorize for each conversation (Git repositories, Azure DevOps activity and wikis), drafts with Codex, Claude Code or DeepSeek, verifies every link and sensitive value in code before sending, and holds back anything it cannot verify. Self-hosted and open source, it also keeps a daily record of your Azure DevOps tasks and implements work items with coding agents on your own computers. One Cargo package with a web interface, a CLI and an MCP server.

## [agent-workflow](https://github.com/elvisbrevi/agent-workflow)

Reusable AI agent skills and a CLI, `lz`, for planning and delivering software work: it turns a GitHub backlog or an Azure DevOps user story into verified deliveries. Works with OpenCode, Claude Code and Codex, with an optional desktop GUI.

## [vidcapture](https://vidcapture.elvisbrevi.cl/)

A Rust CLI that records your macOS screen and audio without leaving the terminal — no GUI, no project files, no export dialog. Stop a capture with one keypress or on a timer, split long sessions into independently playable segments, then pull a millisecond-precise range out of the result and burn in timed text labels, all from the same prompt. Shells out to ffmpeg and published on crates.io.

## [Boceto](https://boceto.elvisbrevi.cl/)

A sketchbook for your phone: eight brushes with stylus pressure, layers with blend modes, lasso, fill and symmetry, plus a few editable shapes for quick diagrams. Two fingers move, zoom and rotate the canvas, and a two-finger tap undoes. It installs from the browser, works offline and keeps your drawings on your device, with no account. Built with TypeScript and Canvas 2D, with the [source on GitHub](https://github.com/elvisbrevi/boceto-app).

## [Sprite Baker](https://github.com/elvisbrevi/sprite-baker)

Turns 3D animations into 2D sprite sheets and GIFs, picking the key poses for you. A desktop editor lets you play the animation, review every pose and check transparency before exporting, and a Blender-powered CLI lets AI agents do the same work from the terminal. Written in Rust with GPUI.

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
