Open infrastructure for AI agents — one terminal runtime, its reusable Go primitives, and a desktop companion.

```text
san             Terminal agent runtime (the flagship CLI)
├── sdk-go      Typed LLM API (six protocols) & composable agent loop
└── tui-go      Line-based differential TUI engine for streaming agents

san-desktop     Optional desktop companion for San (built on Ghostty)
```

### [san](https://github.com/genai-io/san) — Terminal Agent Runtime

A lightweight, model-agnostic terminal agent in a single Go binary. Lean context overhead, cloud or local models, parallel subagents, local session groups, self-learning memory and skills, and a full run inspector — open all the way down.

```bash
brew install genai-io/san/san
```

[Website](https://genai-io.github.io/san/) · [Docs](https://github.com/genai-io/san/blob/main/docs/index.md) · [Slack](https://join.slack.com/t/sanaico/shared_invite/zt-3zvfr8v6f-dchFpvpufY7fKA7tG7lhIg)

### [sdk-go](https://github.com/genai-io/sdk-go) — LLM & Agent SDK

The reusable agent foundation powering San: one typed Go API over six wire protocols from Anthropic, OpenAI, and Google, plus the explicit, composable agent loop around it. Bring your own policy and UI.

[Go Reference](https://pkg.go.dev/github.com/genai-io/sdk-go)

### [tui-go](https://github.com/genai-io/tui-go) — Terminal UI Engine

A lightweight, line-based differential TUI engine for Go, built for streaming AI agent CLIs — `O(viewport)` virtualized rendering, flicker-free synchronized frames, and both fullscreen and inline modes.

[Go Reference](https://pkg.go.dev/github.com/genai-io/tui-go)

### [san-desktop](https://github.com/genai-io/san-desktop) — Desktop Companion

An optional desktop app for San built on Ghostty — ready out of the box on macOS, Windows, and Linux for anyone who prefers a dedicated window over their system terminal.

[Downloads](https://github.com/genai-io/san-desktop/releases/latest)

---

**Also here:** [llm-gateway](https://github.com/genai-io/llm-gateway) *(multi-provider proxy)* · [awesome-agent-evals](https://github.com/genai-io/awesome-agent-evals) · Core repos Apache 2.0.
