# whycorporation/whycodes

⭐ 30 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/whycorporation/whycodes) · [官网](https://why.codes) · 组织维护

**终端里的多供应商编码 Agent，Rust 编写，TUI/CLI 双形态**

以单个原生二进制发布的终端编码 Agent：读取、写入、编辑文件，运行命令，搜索工作区，并通过多轮工具调用驱动 LLM，提供全屏 TUI 与机器可读的一次性 CLI 两种形态。支持多个托管 API 与本地模型服务器，可按运行或会话中途切换供应商；会话可持久化、分支与恢复，带跨会话记忆与可选代码索引；支持 MCP 服务器、LSP、审批模式与可选 OS 沙箱。安装途径含脚本、Homebrew、Cargo 与源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单原生二进制，搜索在进程内完成，Windows 无需 WSL
- 多供应商接入：托管 API、本地模型服务器或任意 OpenAI 兼容端点
- 会话持久化、分支恢复与跨会话记忆（MEMORY.md、语义召回）
- MCP、LSP、技能、插件与 Rust/TypeScript SDK 扩展

## 适用场景

- 在终端里让 AI 代理完成代码搜索、编辑与测试运行
- 在无 API key 环境下通过 Ollama 等本地模型使用编码代理
- 在 CI 中以 JSON/NDJSON 输出无头运行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **A fast, provider-independent coding agent for the terminal, written in Rust.**
> L16: and drives an LLM through multi-turn tool use — in a full-screen TUI or as a
> L164: |**Agents**|`build` (full access), `plan` and `ask` (read-only), and `whycodes`, which explains and repairs its ow

## 星数曲线

```mermaid
xychart-beta
    title "whycorporation/whycodes 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-09", "2026-12-22"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-23 28 → 2026-12-22 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fa4c4e1a5706` · [字段定义](../../DATASET.md)*
