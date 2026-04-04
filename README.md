<link rel="me" href="https://hachyderm.io/@ducks" />

# whoami

Software engineer who enjoys working on developer tooling, backend services,
observability infrastructure, and distributed systems.


## tech

<div>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ruby/ruby-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rails/rails-plain-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nixos/nixos-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vim/vim-original.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original-wordmark.svg" width="100" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-plain-wordmark.svg" width="100" />
</div>

## recent projects

### llm-mux - LLM Multiplexer

Route prompts to multiple LLM backends, run them in parallel, and orchestrate multi-step workflows:

- CLI and HTTP backends (Claude, Codex, Gemini, Ollama, OpenAI-compatible APIs)
- Parallel, first, and fallback execution modes per role
- Declarative TOML workflows with step dependencies and variable interpolation
- Shell, query, apply, and store step types
- Ecosystem memory: persist and query LLM analysis across projects via SQLite

[repo](https://github.com/ducks/llm-mux)
[crates.io](https://crates.io/crates/llm-mux)

### Scrob - Self-Hosted Music Scrobbling

Self-hosted alternative to Last.fm with public profile pages:

- Built with Rust, Axum, and PostgreSQL
- Token-based authentication with bcrypt password hashing
- RESTful API for submitting scrobbles from music players
- Public profile pages showing listening history and stats
- Embedded migrations via sqlx
- Designed for single-user or small community deployment

[repo](https://github.com/ducks/scrob)
[blog post](https://jakegoldsborough.com/blog/2026/building-scrob-self-hosted-scrobbling/)

### pond-nix - Declarative VPS Infrastructure

NixOS-based infrastructure management for personal services:

- Manages Gitea, Woodpecker CI, Scrob, GoatCounter (3 instances), Caddy
- Fully declarative configuration with atomic rollbacks
- Reproducible builds and deployments via Nix
- Service definitions in version control
- Simple deployment: `nixos-rebuild switch`
- Migration from manual systemd setup to declarative NixOS

[repo](https://github.com/ducks/pond-nix)
[blog post](https://jakegoldsborough.com/blog/2026/real-declarative-infrastructure-nixos/)

### Jobchain - Verifiable Employment Credentials

Signed by employers, verified by anyone. CLI for issuing and verifying W3C Verifiable Credentials:

- Ed25519 signatures with did:web issuer identity
- Issue, amend, and verify employment credentials
- Static-site wallet generator for hosting credentials anywhere
- No blockchain — DNS and public key crypto, same as HTTPS

[repo](https://github.com/ducks/jobchain)

### claux - Terminal AI Coding Assistant

A terminal-based AI coding assistant written in Rust:

- Streaming chat with tool execution (Read, Write, Edit, Bash, Agent, etc.)
- Multi-provider support (Anthropic, OpenAI, Ollama, any OpenAI-compatible endpoint)
- Session persistence, compaction, and model switching mid-conversation
- Interactive permissions with per-session allow-listing
- Full-screen TUI mode with markdown rendering
- OAuth support, cost tracking, sub-agents

[repo](https://github.com/ducks/claux)
[crates.io](https://crates.io/crates/claux)

### finna - Multi-Model Debate and Implement

Takes an idea, debates it across AI models, creates specs, and implements:

- Debate stage: multiple models independently analyze an idea
- Consensus: synthesize proposals into a unified approach
- Spec: generate detailed implementation specs for each step
- Implement: models propose edits, applied as feature branches

[repo](https://github.com/ducks/finna)
[crates.io](https://crates.io/crates/finna)

### JOBL + SRG - Structured Resume Tooling

A TOML-based resume format with strict validation and static generation:

- **JOBL**: Structured resume specification with version-aware parsing
- Type-safe validation with comprehensive error reporting
- Portable `.jobl` files for version control and collaboration
- **SRG**: Static generator converting JOBL to HTML and PDF
- Clean, professional templates optimized for screen and print

[JOBL repo](https://github.com/ducks/JOBL)
[SRG repo](https://github.com/ducks/SRG)

### Shellcast - TUI Podcast Player

Terminal-based podcast player with RSS/Atom feed support:

- Built with ratatui and crossterm
- Podcast discovery via gpodder.net integration
- Episode playback with ALSA/CPAL audio backend
- Persistent library storage

[repo](https://github.com/ducks/shellcast)

## Interests

- Rust (TUI development, audio processing, systems programming)
- TypeScript, Node.js
- Ruby on Rails & Discourse plugin development
- Systems design & distributed systems
- Observability & monitoring (Prometheus, metrics exporters)
- Infrastructure automation (Docker, CI/CD, Makefiles)
- Developer tooling & CLI applications
- Music metadata standards (ID3, RSS/Atom feeds)
