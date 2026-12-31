# Project index

[Back to my profile](README.md) · [Writing](https://whoisclebs.com/en/writing/) · [Sponsor my work](https://github.com/sponsors/whoisclebs)

## The Paco programming language

**[Paco](https://github.com/pacolang/paco)** compiles to a single native executable. To see what the compiler can check before a program runs, [change the dimensions of a matrix](https://pacolang.org/#shapes) and compare the result with the [language design](https://github.com/pacolang/rfcs/blob/main/text/0020-shape-generics.md).

- **Write a service.** The [notes API](https://github.com/pacolang/examples/tree/main/notes-api) uses the [HTTP](https://github.com/pacolang/http) and [JSON](https://github.com/pacolang/json) libraries.
- **Build a command-line app.** The [task list](https://github.com/pacolang/examples/tree/main/todo) shows how to handle subcommands with [CLI](https://github.com/pacolang/cli).
- **Explore numerical computing.** [Tensor](https://github.com/pacolang/tensor) gives multidimensional arrays shapes that the compiler can check.

[Language documentation](https://pacolang.org/docs/) · [Example programs](https://github.com/pacolang/examples) · [Design proposals](https://github.com/pacolang/rfcs)

## Payments and HTTP

- **[gw.emulator](https://github.com/whoisclebs/gw.emulator)** simulates payment flows for Adiq, Cielo, PagBank and Rede. The [scenario engine](https://github.com/whoisclebs/gw.emulator/blob/main/internal/core/simulator/simulator.go) can drop the connection after the provider processes a payment.
- **[Golpher](https://github.com/go-golpher/golpher)** adds route groups and middleware to Go’s `net/http`. [Read the design notes in Portuguese](https://whoisclebs.com/projetos/golpher/).
- **[Heindall](https://github.com/whoisclebs/heindall)** scores transactions by finding the five closest examples in a reference dataset. Explore the [Golpher](https://github.com/whoisclebs/heindall/tree/main/apps/api) and [fasthttp](https://github.com/whoisclebs/heindall-fasthttp/tree/main/apps/api) versions.
- **[Tuxedo](https://github.com/whoisclebs/tuxedo)** is a Go HTTP client for chaining request options, tracing calls and decoding JSON responses.
- **[cep-api](https://github.com/whoisclebs/cep-api)** looks up Brazilian postal codes using Golpher and a read-only SQLite database. The service can swap databases while it runs.

## Developer tools

- **[rsgit](https://github.com/whoisclebs/rsgit)** serves a read-only web interface for Git repositories. The [Rust reader](https://github.com/whoisclebs/rsgit/blob/main/src/git.rs) walks trees and reads loose and packed objects directly.
- **[CrewTUI](https://github.com/whoisclebs/crewtui)** is a Rust framework for terminal interfaces. Its [mock coding assistant](https://github.com/whoisclebs/crewtui/blob/main/examples/agent.rs) streams replies while you scroll through a long history.
- **[Arch3](https://github.com/whoisclebs/arch3-diagram)** describes systems, containers and components in code. [Draw a first diagram](https://whoisclebs.github.io/arch3-diagram/guides/first-diagram) or [trace a checkout](https://github.com/whoisclebs/arch3-diagram/blob/main/examples/commerce.arch3.json) from the web app to the orders database.
- **[Heimdall Lint](https://github.com/whoisclebs/heimdall-lint)** checks environment files against a schema before containers start. [Compare valid and broken configurations](https://github.com/whoisclebs/heimdall-lint/tree/main/examples/basic).
- **[Depenspect](https://github.com/whoisclebs/depenspect)** looks up which versions of an npm package the maintainer deprecated and returns the notices.
- **[Sentinel](https://github.com/whoisclebs/sentinel)** is a prototype for checking whether release notes cover operational changes across repositories, from database migrations to new environment variables.

## Coding agents

- **[YandeCode](https://github.com/whoisclebs/yandecode)** combines keyword and semantic search over a local repository for Claude Code. [Measure retrieval quality](https://github.com/whoisclebs/yandecode#benchmarks) on a small test repository.
- **[OpenSpec Governance](https://github.com/whoisclebs/openspec-governance)** uses Claude Code hooks to check that a change has a plan and acceptance criteria before edits begin.
- **[Skills](https://github.com/whoisclebs/skills)** collects small workflows for Codex and Claude Code. [Draft Commit](https://github.com/whoisclebs/skills/blob/main/plugins/git-workflow/skills/draft-commit/SKILL.md) reads a staged diff and suggests a commit message.
- **[CrewCode](https://github.com/whoisclebs/crewcode)** is my fork of OpenCode. It keeps sessions and configuration on the developer’s machine and connects to the model providers they choose.

## Games and engines

- **[Seishin](https://github.com/whoisclebs/seishin)** is a 2D engine prototype in Rust. The [mini-RPG](https://github.com/whoisclebs/seishin/tree/main/examples/mini_rpg) ties together a tile map, a moving camera and character interactions.
- **[Struzi2d](https://github.com/whoisclebs/struzi2d)** explores 2D rendering with TypeScript and PixiJS. The [layer manager](https://github.com/whoisclebs/struzi2d/blob/main/packages/engine/src/core/graphics/layers/layer-manager.ts) controls the drawing order.
- **[GameSmith](https://github.com/whoisclebs/gamesmith)** gives coding agents game development workflows from prototyping through playtesting. Start with the [Godot](https://github.com/whoisclebs/gamesmith/blob/main/skills/gamesmith-godot/SKILL.md) or [Blender](https://github.com/whoisclebs/gamesmith/blob/main/skills/gamesmith-blender/SKILL.md) skills.

## Experiments

- **[DicomLens](https://github.com/whoisclebs/dicom.lens)** explores machine learning on medical images. The [research notebooks](https://github.com/whoisclebs/dicom.lens/tree/main/ml/notebooks) cover age estimation and breast cancer imaging.
- **[Filebara](https://github.com/whoisclebs/filebara)** is a browser-to-browser file transfer prototype. The [transfer flow](https://github.com/whoisclebs/filebara#how-it-works) shows how two peers connect over WebRTC.
- **[ledact.js](https://github.com/whoisclebs/ledact.js)** is a small exercise in building a UI renderer. [Read the implementation](https://github.com/whoisclebs/ledact.js/blob/main/src/ledact.js) to see how an element tree becomes DOM nodes.
