# exYze/rift

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/exYze/rift) · 个人维护

**面向本地模型的 Rust 终端编程 agent**

以 Rust 编写的终端编程 agent，单一约 14MB 二进制，不依赖 Node 或 Python。优先对接本地模型运行时（Ollama 原生 API 与 OpenAI 兼容服务器），云提供商可选。针对本地模型的滚动流式 UX、上下文膨胀、工具调用脆弱性提供机制，并支持并行探索、MCP 接入、插件、LSP 诊断、GitHub Actions 集成、VS Code 扩展与桌面应用。提供 Homebrew、脚本、scoop、cargo 源码及预编译二进制多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，无 Node/Python 依赖，支持 macOS/Linux/Windows 预编译产物
- Ollama 原生 /api/chat 协议与 OpenAI 兼容服务器（vLLM、LM Studio、llama.cpp）作为一等目标
- WarpDrive 在隔离 git worktree 中并行运行 agent 并合并差异
- 支持 MCP 服务器接入与让 agent 自建 skill/MCP 扩展

## 适用场景

- 在终端里用本地模型完成修 bug、改代码、验证的任务
- 在自托管模型服务器上以 headless 方式处理 issue/PR
- 多模型并行竞速选优并合并结果
- 在 VS Code 侧边栏或桌面应用中使用同一 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A fast, flicker-free terminal coding agent built in Rust for **local models** — Ollama's native API and OpenAI-compa
> L19: Rift is a ground-up Rust answer to opencode/Crush-style agents, designed around the three failure modes that plague

## 星数曲线

```mermaid
xychart-beta
    title "exYze/rift 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-25 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `14c15d414ca1` · [字段定义](../../DATASET.md)*
