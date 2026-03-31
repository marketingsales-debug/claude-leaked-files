# Claude Code — Leaked Source (2026-03-31)

On March 31, 2026, the full source code of Anthropic's Claude Code CLI was leaked via a `.map` file exposed in their npm registry. This repository contains the reconstructed source snapshot.

## 🔓 Reconstructed Architecture

Claude Code is a local server and command-line interface that turns your computer into a control terminal for advanced AI agents. Unlike traditional web interfaces, it features a custom terminal rendering engine, multi-agent orchestration, and extensive tool integration.

### Feature Flags
Claude Code uses `bun:bundle`'s `feature()` for compile-time dead code elimination. Key features include:
- **KAIROS**: Assistant / daily-log mode
- **PROACTIVE**: Proactive autonomous mode
- **BRIDGE_MODE**: VS Code / JetBrains IDE bridge
- **VOICE_MODE**: Native audio capture support
- **CHICAGO_MCP**: Computer Use (screen control)

---

## 🏗️ Architecture Overview

### Core Engine
| Directory | Description |
| :--- | :--- |
| `coordinator/` | The main orchestration loop — manages conversation turns and agent execution flow. |
| `QueryEngine.ts` | Interface for the Claude API, handles streaming responses. |
| `context/` | Context window management — handles compression and window limits. |
| `Tool.ts` / `tools.ts` | Tool registration, dispatch, and base tool interfaces. |

### Tools (The Core Power)
Claude Code utilizes a wide array of specialized tools:
- **BashTool**: Execute shell commands.
- **FileEditTool**: Make targeted, surgical edits to files.
- **AgentTool**: Spawn autonomous sub-agents for complex tasks.
- **MCPTool**: Model Context Protocol integration for external servers.
- **LSPTool**: Language Server Protocol for deep code intelligence.
- **WebSearch/Fetch**: Browse and extract content from the web.

### Terminal UI (Ink-based)
| Directory | Description |
| :--- | :--- |
| `ink/` | Custom terminal rendering engine built on Ink/React with Yoga layout. |
| `components/` | High-level UI elements (diff views, prompt inputs, spinners). |
| `screens/` | Full-screen terminal views. |
| `vim/` | Full Vim emulation (motions, operators, text objects). |

---

## 🛠️ Project Structure

- **`commands/`**: 80+ slash commands (e.g., `/compact`, `/plan`, `/doctor`, `/cost`).
- **`services/`**: Core background services (MCP, LSP, Analytics, OAuth, Memory Extraction).
- **`utils/permissions/`**: Permission rules and safety policies for autonomous execution.
- **`state/`**: Application state and settings management.
- **`buddy/`**: Companion sprite animation system.

---

## ⚠️ Disclaimer
This repository is for **Security Research and Educational Purposes only**. It is a reconstructed snapshot of the leaked source code.
