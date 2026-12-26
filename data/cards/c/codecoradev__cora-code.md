# codecoradev/cora-code

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/codecoradev/cora-code) · [官网](https://codecora.dev) · 组织维护

**BYOK 的 CLI AI 代码审查与代码索引工具**

Cora 是一个 Rust 编写的本地 CLI，提供 AI 代码审查与代码智能：对暂存/分支/未推送变更执行审查，内置无需 LLM 的确定性扫描（规则、安全模式、密钥检测），并支持质量阈值门槛与 SARIF 输出。它内置本地代码索引（18 种语言符号、调用图）、FTS5+嵌入+图混合语义搜索，随发布二进制携带 33.5MB 嵌入模型，可离线运行。用户自带 API key 选择任意模型，或让 AI 编码代理通过 hooks/MCP/技能集成调用 cora。支持 GitHub Actions 等多 CI 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入任意模型：OpenAI、Anthropic、Groq、Ollama、Z.AI 或任何 OpenAI 兼容 API，也可无 key 运行确定性检查
- 本地代码索引：18 种语言符号与调用图，FTS5+本地嵌入模型+图的混合语义搜索
- cora install 为 Claude Code 等五个编码代理配置 hooks+MCP+skill，MCP server 提供 23 个工具
- 单个原生 Rust 二进制，Linux/macOS/Windows 无运行时依赖

## 适用场景

- 在终端或 CI 中对 PR 和暂存变更做质量门槛审查
- 为 AI 编码代理提供代码语义搜索与 MCP 工具
- 不上传代码到云端，本地完成索引与确定性扫描

## 场景标签

`代码审查` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L11: **Cora** is a fast, native CLI for AI-powered code review and code intelligence — in your terminal, CI/CD, git hook
> L121: - 🔌 **MCP server** — 23 tools for AI coding agents (review, search, brain, debt, trace, dead code, graph query, ag
> L125: **Built to run anywhere** — a single native Rust binary with no runtime dependencies for Linux, macOS and Windows.

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/cora-code 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `44bf99769936` · [字段定义](../../DATASET.md)*
