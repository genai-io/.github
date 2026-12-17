# GenAI Lab

**Open-source agent infrastructure in Go.**

A layered, zero-bloat stack for building and running terminal AI agents — from the interactive CLI down to the LLM SDK and terminal rendering engine.

| Project | Role | Install |
| --- | --- | --- |
| [**san**](https://github.com/genai-io/san) | Terminal agent runtime in a single native Go binary | `brew install genai-io/san/san` |
| [**sdk-go**](https://github.com/genai-io/sdk-go) | Typed multi-provider LLM & agent loop SDK | `go get github.com/genai-io/sdk-go` |
| [**tui-go**](https://github.com/genai-io/tui-go) | Line-based differential TUI engine for streaming CLIs | `go get github.com/genai-io/tui-go` |

---

### [san](https://github.com/genai-io/san)

Single-binary terminal agent runtime built on `sdk-go` and `tui-go`. No Node.js or Python runtime required.

- **Minimal overhead** — ~12 MB binary, ~0.01s cold start, ~2.3k tokens of harness context.
- **Model-agnostic & extensible** — Bring any provider; customize prompts, skills, personas, MCP servers, hooks, and permissions.
- **Multi-agent & inspectable** — Parallel subagents, cross-session groups, autopilot, and full request replay via `san inspector`.

[Website](https://genai-io.github.io/san/) · [Getting started](https://genai-io.github.io/san/getting-started.html) · [Docs](https://github.com/genai-io/san/blob/main/docs/index.md) · [简体中文](https://github.com/genai-io/san/blob/main/README.zh.md)

### [sdk-go](https://github.com/genai-io/sdk-go)

Lightweight Go SDK for LLM calls and agent execution, organized in two packages:

- **`pkg/ai`** — One typed API across Anthropic, OpenAI, and Google protocols (streaming, tool calling, structured outputs, typed errors, 28-vendor catalog, explicit credentials).
- **`pkg/agent`** — Event-driven reason-and-act loop with parallel tool execution, lifecycle hooks, and resumable sessions.

[Go Reference](https://pkg.go.dev/github.com/genai-io/sdk-go) · [README](https://github.com/genai-io/sdk-go#readme) · [中文文档](https://github.com/genai-io/sdk-go/blob/main/README.zh-CN.md)

### [tui-go](https://github.com/genai-io/tui-go)

Line-based differential terminal UI engine in Go, purpose-built for streaming AI agent CLIs:

- **O(viewport) streaming** — Virtualized `List` with O(1) dirty tracking (~14 µs/frame at 50k lines) and flicker-free DEC 2026 row diffs.
- **Composable layout, dual modes** — `Box`, `VStack`/`HStack`, `Scroll`, and `List` across live-switchable `ModeFullscreen` and `ModeInline`.
- **Modern terminal support** — Streaming Markdown, multi-line `Editor` with IME cursor, overlays, Kitty/iTerm2 inline images, adaptive themes, and `term.Headless` testing.

[Go Reference](https://pkg.go.dev/github.com/genai-io/tui-go) · [README](https://github.com/genai-io/tui-go#readme)

---

### More repositories

- [llm-gateway](https://github.com/genai-io/llm-gateway) — Multi-provider LLM gateway with Anthropic- and OpenAI-compatible endpoints
- [personas](https://github.com/genai-io/personas) · [ml-researcher](https://github.com/genai-io/ml-researcher) — Reusable agent personas for San
- [awesome-agent-evals](https://github.com/genai-io/awesome-agent-evals) — Curated evaluation resources, benchmarks, and frameworks for AI agents
- [homebrew-san](https://github.com/genai-io/homebrew-san) — Official Homebrew tap for San
