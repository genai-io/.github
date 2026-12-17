### [san](https://github.com/genai-io/san) — Terminal Agent Runtime

An open-source, model-agnostic terminal coding agent shipped as a single native Go binary (~12 MB, ~0.01s cold start, ~2.3k tokens of harness overhead). Built on `sdk-go` and `tui-go`, it supports any model provider, custom prompts, skills, MCP servers, parallel subagents, cross-session groups, and full turn replay in `san inspector`.

[Website](https://genai-io.github.io/san/) · [Getting Started](https://genai-io.github.io/san/getting-started.html) · [Docs](https://github.com/genai-io/san/blob/main/docs/index.md) · [简体中文](https://github.com/genai-io/san/blob/main/README.zh.md)

### [sdk-go](https://github.com/genai-io/sdk-go) — Multi-Provider LLM & Agent SDK

A lightweight, typed Go SDK split into `pkg/ai` (one unified API across Anthropic, OpenAI, and Google protocols with streaming, tool calling, and structured outputs) and `pkg/agent` (an event-driven reason-and-act loop with parallel tools, lifecycle hooks, and resumable sessions).

[Go Reference](https://pkg.go.dev/github.com/genai-io/sdk-go) · [README](https://github.com/genai-io/sdk-go#readme) · [中文文档](https://github.com/genai-io/sdk-go/blob/main/README.zh-CN.md)

### [tui-go](https://github.com/genai-io/tui-go) — Differential Terminal UI Engine

A fast, line-based differential TUI engine for Go built for streaming AI agent CLIs, with virtualized O(viewport) rendering, DEC 2026 flicker-free diffs, composable layouts, and live switching between fullscreen and inline modes. Ships with streaming Markdown, a multi-line IME-ready editor, overlays, Kitty/iTerm2 inline images, adaptive themes, and headless testing.

[Go Reference](https://pkg.go.dev/github.com/genai-io/tui-go) · [README](https://github.com/genai-io/tui-go#readme)

---

### Ecosystem

- **[llm-gateway](https://github.com/genai-io/llm-gateway)** — Multi-provider LLM gateway with Anthropic- and OpenAI-compatible endpoints
- **[personas](https://github.com/genai-io/personas)** · **[ml-researcher](https://github.com/genai-io/ml-researcher)** — Reusable domain personas for San
- **[awesome-agent-evals](https://github.com/genai-io/awesome-agent-evals)** — Curated evaluation frameworks, benchmarks, and methodology for AI agents
- **[homebrew-san](https://github.com/genai-io/homebrew-san)** — Official Homebrew tap for San
