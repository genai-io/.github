# GenAI Lab

**Open-source AI agent infrastructure in Go.**

We build a modular, low-overhead Go stack for terminal AI agents — spanning the
interactive runtime, the multi-provider LLM and agent loop SDK, and the
differential terminal UI engine. Every layer is small, inspectable, and designed
to work standalone or together.

---

### [san](https://github.com/genai-io/san) — Terminal Agent Runtime

An open-source, model-agnostic terminal coding agent shipped as a single native
Go binary (~12 MB, ~0.01s cold start, zero Node.js or Python dependencies).
Built directly on `sdk-go` and `tui-go`.

- **Minimal context overhead** — ~2.3k tokens of harness instructions leave the context window for your codebase and task.
- **Open & extensible** — Connect any model provider; customize system prompts, skills, personas, MCP servers, hooks, and execution permissions.
- **Multi-agent & inspectable** — Parallel subagents, cross-session groups, autopilot, and full turn-by-turn replay in `san inspector`.

```bash
brew install genai-io/san/san
```

[Website](https://genai-io.github.io/san/) · [Getting Started](https://genai-io.github.io/san/getting-started.html) · [Documentation](https://github.com/genai-io/san/blob/main/docs/index.md) · [简体中文](https://github.com/genai-io/san/blob/main/README.zh.md)

### [sdk-go](https://github.com/genai-io/sdk-go) — Multi-Provider LLM & Agent SDK

A typed, zero-magic Go SDK for calling foundation models and building
production agent loops, organized into two focused packages:

- **`pkg/ai`** — Unified typed API across six wire protocols from Anthropic, OpenAI, and Google, with streaming, tool calling, structured outputs, typed errors, a 28-vendor catalog, and explicit credential handling.
- **`pkg/agent`** — Event-driven reason-and-act execution loop with parallel tool calls, lifecycle interception hooks, and resumable session state.

```bash
go get github.com/genai-io/sdk-go
```

[Go Reference](https://pkg.go.dev/github.com/genai-io/sdk-go) · [README](https://github.com/genai-io/sdk-go#readme) · [中文文档](https://github.com/genai-io/sdk-go/blob/main/README.zh-CN.md)

### [tui-go](https://github.com/genai-io/tui-go) — Differential Terminal UI Engine

A fast, lightweight, line-based differential TUI engine for Go, engineered
specifically for high-frequency streaming AI agent CLIs:

- **O(viewport) streaming** — Virtualized `List` with O(1) dirty tracking (~14 µs/frame at 50k lines) and flicker-free DEC 2026 synchronized row diffs.
- **Composable layout & dual screen modes** — Declarative `Box`, `VStack`/`HStack`, `Scroll`, and `List` containers with live switching between `ModeFullscreen` and `ModeInline`.
- **Modern terminal capabilities** — Streaming Markdown, multi-line `Editor` with IME cursor, anchored overlays, Kitty/iTerm2 inline images, adaptive dark/light themes, and `term.Headless` testing.

```bash
go get github.com/genai-io/tui-go
```

[Go Reference](https://pkg.go.dev/github.com/genai-io/tui-go) · [README](https://github.com/genai-io/tui-go#readme)

---

### Ecosystem

- **[llm-gateway](https://github.com/genai-io/llm-gateway)** — Universal LLM gateway with Anthropic- and OpenAI-compatible endpoints and multi-provider routing
- **[personas](https://github.com/genai-io/personas)** · **[ml-researcher](https://github.com/genai-io/ml-researcher)** — Reusable domain personas for San
- **[awesome-agent-evals](https://github.com/genai-io/awesome-agent-evals)** — Curated evaluation frameworks, benchmarks, and methodology for AI agents
- **[homebrew-san](https://github.com/genai-io/homebrew-san)** — Official Homebrew tap for San
