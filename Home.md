<html><head></head><body><h1><span>Ruby Orchestrator</span></h1><p><strong><span>A Ruby and Rust-based framework for AI model orchestration and controlled workflow execution.</span></strong></p><p><span>Ruby Orchestrator is an orchestration framework designed to bring multiple AI providers, reusable workflows, persistent execution state, and safety controls into a unified environment.</span></p><p><span>The project combines Ruby's flexibility with Rust-based workflow validation to provide a structured foundation for building AI-powered systems.</span></p><h2><span>Core Principles</span></h2><p><span>Ruby Orchestrator is built around four principles:</span></p>
Principle | Description
-- | --
Cycle | Maintain repeatable execution cycles.
Learn | Carry relevant context and feedback between operations.
Automate | Execute reusable tasks through defined workflows.
Connect | Integrate AI providers and external capabilities.

<h2><span>Architecture</span></h2><p><span>The framework is organized around several main components.</span></p><h3><span>Model Bridge</span></h3><p><span>A unified interface for communicating with different AI providers.</span></p><p><span>Currently implemented providers:</span></p><ul><li><p><span>Google Gemini</span></p></li><li><p><span>Anthropic Claude</span></p></li><li><p><span>OpenAI</span></p></li><li><p><span>xAI Grok</span></p></li><li><p><span>Meta Muse (custom Responses-compatible endpoint)</span></p></li></ul><h3><span>Workflow Engine</span></h3><p><span>A YAML-based workflow execution system supporting registered handlers, sequential execution, and collected step outputs.</span></p><h3><span>Workflow Safety</span></h3><p><span>A Rust-powered validation layer responsible for checking workflow definitions, handler permissions, file paths, and approval requirements.</span></p><h3><span>Memory &amp; Persistence</span></h3><p><span>A SQLite-backed storage layer for recording workflow execution states, inputs, results, and errors.</span></p><h3><span>Orchestrator</span></h3><p><span>The central Ruby component responsible for managing workflow runs, execution state transitions, and persistence.</span></p><h2><span>Quick Navigation</span></h2><ul><li><p><a href="app://-/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="app://-/Architecture"><span>Architecture</span></a></p></li><li><p><a href="app://-/Workflow-System"><span>Workflow System</span></a></p></li><li><p><a href="app://-/Safety-Architecture"><span>Safety Architecture</span></a></p></li><li><p><a href="app://-/Model-Bridge"><span>Model Bridge</span></a></p></li><li><p><a href="app://-/Memory-and-Persistence"><span>Memory &amp; Persistence</span></a></p></li><li><p><a href="app://-/Development-and-Testing"><span>Development &amp; Testing</span></a></p></li><li><p><a href="app://-/Roadmap"><span>Roadmap</span></a></p></li></ul><h2><span>Technology Stack</span></h2><ul><li><p><strong><span>Ruby</span></strong><span> — Main orchestration and workflow execution layer.</span></p></li><li><p><strong><span>Rust</span></strong><span> — Workflow validation and safety layer.</span></p></li><li><p><strong><span>SQLite</span></strong><span> — Persistent execution storage.</span></p></li><li><p><strong><span>YAML</span></strong><span> — Workflow definitions.</span></p></li><li><p><strong><span>Minitest</span></strong><span> — Automated testing.</span></p></li><li><p><strong><span>Rake</span></strong><span> — Build and test automation.</span></p></li></ul><h2><span>Project Status</span></h2><p><span>Ruby Orchestrator is under active development.</span></p><p><span>The current codebase contains working foundations for model communication, workflow loading and execution, safety validation, and SQLite persistence.</span></p><p><span>Some architectural areas, including broader MCP integration and scheduling capabilities, are not yet documented as completed implementations.</span></p><h2><span>Repository</span></h2><p><a href="https://github.com/Rahman-45-ui/Ruby-Orchestrator"><span>GitHub Repository</span></a></p><div><hr></div><p><em><span>Ruby Orchestrator — One orchestration layer. Multiple AI providers. Controlled execution.</span></em></p></body></html># Ruby Orchestrator

**A Ruby and Rust-based framework for AI model orchestration and controlled workflow execution.**

Ruby Orchestrator is an orchestration framework designed to bring multiple AI providers, reusable workflows, persistent execution state, and safety controls into a unified environment.

The project combines Ruby's flexibility with Rust-based workflow validation to provide a structured foundation for building AI-powered systems.

## Core Principles

Ruby Orchestrator is built around four principles:

| Principle | Description |
|---|---|
| **Cycle** | Maintain repeatable execution cycles. |
| **Learn** | Carry relevant context and feedback between operations. |
| **Automate** | Execute reusable tasks through defined workflows. |
| **Connect** | Integrate AI providers and external capabilities. |

## Architecture

The framework is organized around several main components.

### Model Bridge
A unified interface for communicating with different AI providers.

Currently implemented providers:
- Google Gemini
- Anthropic Claude
- OpenAI
- xAI Grok
- Meta Muse (custom Responses-compatible endpoint)

### Workflow Engine
A YAML-based workflow execution system supporting registered handlers, sequential execution, and collected step outputs.

### Workflow Safety
A Rust-powered validation layer responsible for checking workflow definitions, handler permissions, file paths, and approval requirements.

### Memory & Persistence
A SQLite-backed storage layer for recording workflow execution states, inputs, results, and errors.

### Orchestrator
The central Ruby component responsible for managing workflow runs, execution state transitions, and persistence.

## Quick Navigation

- [[Getting Started](app://-/Getting-Started)](Getting-Started)
- [[Architecture](app://-/Architecture)](Architecture)
- [[Workflow System](app://-/Workflow-System)](Workflow-System)
- [[Safety Architecture](app://-/Safety-Architecture)](Safety-Architecture)
- [[Model Bridge](app://-/Model-Bridge)](Model-Bridge)
- [[Memory & Persistence](app://-/Memory-and-Persistence)](Memory-and-Persistence)
- [[Development & Testing](app://-/Development-and-Testing)](Development-and-Testing)
- [[Roadmap](app://-/Roadmap)](Roadmap)

## Technology Stack

- **Ruby** — Main orchestration and workflow execution layer.
- **Rust** — Workflow validation and safety layer.
- **SQLite** — Persistent execution storage.
- **YAML** — Workflow definitions.
- **Minitest** — Automated testing.
- **Rake** — Build and test automation.

## Project Status

Ruby Orchestrator is under active development.

The current codebase contains working foundations for model communication, workflow loading and execution, safety validation, and SQLite persistence.

Some architectural areas, including broader MCP integration and scheduling capabilities, are not yet documented as completed implementations.

## Repository

[[GitHub Repository](https://github.com/Rahman-45-ui/Ruby-Orchestrator)](https://github.com/Rahman-45-ui/Ruby-Orchestrator)

---

*Ruby Orchestrator — One orchestration layer. Multiple AI providers. Controlled execution.*