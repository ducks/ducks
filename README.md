<link rel="me" href="https://hachyderm.io/@ducks" />

![On the Pond — a living flock below Mount Hood](https://raw.githubusercontent.com/ducks/on-the-pond/main/lake/pond.gif)

# whoami

Software engineer working mostly on AI agent tooling and self-hosted,
own-your-stack infrastructure. I like building small, sharp tools in Rust,
owning every layer of my own systems, and writing about what breaks along the
way.

I write regularly at [jakegoldsborough.com](https://jakegoldsborough.com).


## tech

<div>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ruby/ruby-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rails/rails-plain-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nixos/nixos-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vim/vim-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original-wordmark.svg" width="100" />
</div>


## AI agent tooling

I build the layer between models and real work: harnesses, orchestration,
evaluation, and the plumbing that lets agents contribute to real codebases.

### claux — terminal agent harness

A Rust terminal agent harness for multi-provider models: tools, permissions,
sessions, cost tracking, and isolated evaluations. Built from scratch to
understand agent mechanics from the inside.

[repo](https://github.com/ducks/claux) ·
[crates.io](https://crates.io/crates/claux) ·
[writeup](https://jakegoldsborough.com/blog/2026/rewriting-claude-code-in-rust-with-claude/)

### llm-mux — LLM multiplexer & workflow runner

Route prompts to multiple backends and orchestrate multi-step workflows.
Declarative TOML workflows, parallel/first/fallback execution, apply-and-verify
steps. The reproducible "Makefile for LLMs."

[repo](https://github.com/ducks/llm-mux) ·
[writeup](https://jakegoldsborough.com/blog/2026/llm-mux-workflow-orchestration/)

### replaybook — durable infrastructure-agent evaluation

Evaluate infrastructure agents against isolated, stateful incidents and verify
their repairs survive a restart and a full host reboot.

[repo](https://github.com/ducks/replaybook) ·
[writeup](https://jakegoldsborough.com/blog/2026/evaluating-infrastructure-agents-in-running-systems/)

### skillz — a package manager for agent skills

Install, share, and manage skills for Claude Code and Codex.

[repo](https://github.com/ducks/skillz) ·
[writeup](https://jakegoldsborough.com/blog/2026/skillz-package-manager-for-claude-skills/)


## Self-hosted, own-your-stack

Tools for owning every layer of your own systems: capture, index, publish,
infrastructure.

### raft — a knowledge graph over your notes and repos

A personal knowledge graph grown from your markdown notes and git repos.
Queryable from the CLI, walkable by agents over MCP. Deterministic, read-only,
and fused with git history.

[repo](https://github.com/ducks/raft) ·
[writeup](https://jakegoldsborough.com/blog/2026/raft-a-graph-over-the-plain-text-log/)

### webstead — federated personal site platform

A federated personal-site platform with built-in ActivityPub and threaded
conversations. "Discourse for one person."

[repo](https://github.com/ducks/webstead)

### pond-nix — declarative VPS infrastructure

The NixOS config for my VPS: Gitea, GoatCounter, Caddy, and a growing set of
small self-hosted services, all declarative with atomic rollbacks.

[repo](https://github.com/ducks/pond-nix) ·
[writeup](https://jakegoldsborough.com/blog/2026/real-declarative-infrastructure-nixos/)

### lemma — a language-course compiler

Turns structured language data (YAML) into lessons and Anki decks.
Language-agnostic: every language is data, not code.

[repo](https://github.com/ducks/lemma) ·
[writeup](https://jakegoldsborough.com/blog/2026/lemma-a-language-course-compiler/)


## Software that doesn't have to justify itself

Some things I build because they're funny, or beautiful, or just to see if they
work. [Here's why.](https://jakegoldsborough.com/blog/2026/software-doesnt-have-to-justify-itself/)

### petri — Conway's Game of Life inside n8n

An artificial-life experiment where n8n is the physics engine, the database,
the display, and a resident Victorian naturalist filing field reports.

[repo](https://github.com/ducks/petri) ·
[writeup](https://jakegoldsborough.com/blog/2026/petri-conways-game-of-ai-life-in-n8n/)

### glow — give your coding agent a physical presence

Drive a VIA/QMK keyboard's RGB from the host, so a big button on my desk glows
with whatever the agent is doing. No firmware flash.

[repo](https://github.com/ducks/glow) ·
[writeup](https://jakegoldsborough.com/blog/2026/glow-the-big-button-that-glows-with-claude/)

### schrödinger's life — a creature that dies when unobserved

A collective website whose creature is alive only while someone is watching it.
When the last observer leaves, it dies permanently.

[repo](https://github.com/ducks/schrodingers-life) ·
[writeup](https://jakegoldsborough.com/blog/2026/schrodingers-life-website-dies-when-nobody-is-looking/)


## Interests

- Rust: CLIs, TUIs, systems programming, small sharp tools
- AI agent tooling: harnesses, orchestration, evaluation, MCP
- Self-hosting and declarative infrastructure (NixOS)
- The open, own-your-stack web (ActivityPub, POSSE)
- Writing about the process, failures included

More at [jakegoldsborough.com](https://jakegoldsborough.com) ·
[all repos](https://github.com/ducks?tab=repositories).
