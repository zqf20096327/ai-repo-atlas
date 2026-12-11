# codecoradev/cora-code

⭐ 31 · Rust · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/codecoradev/cora-code) · [官网](https://codecora.dev) · 组织维护 · 中文 README

**给开发者的终端 AI 代码审查 CLI：BYOK 接任意模型**

Cora 是单个 Rust 原生二进制的 CLI 工具，在终端、git hooks、CI/CD 与 AI 编码代理中运行：对暂存/分支/未推送变更执行代码审查、文件扫描与提交信息生成；无 LLM 时仍可运行规则、安全模式与密钥检测等确定性检查。内置本地代码索引（符号、调用图、18 语言）与混合语义搜索（FTS5+本地嵌入模型+图），发布二进制携带 33.5 MB potion-code-16M-v2 模型可离线使用。审查判定模型由用户自带 API key 选择。通过 `cora install` 为 Claude Code 等代理配置 hooks/MCP，并内置 22 工具的 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 OpenAI/Anthropic/Groq/Ollama/Z.AI 或任意 OpenAI 兼容 API，无 key 时运行确定性检查
- 本地代码索引：18 语言符号与调用图、FTS5+本地嵌入+图的混合语义搜索，离线可用、无 GPU 要求
- cora install 为 Claude Code、Hermes、pi、omp、opencode 配置 hooks+MCP+skill；内置 22 工具 MCP server
- SARIF 输出上传 GitHub Code Scanning，CI 质量门禁阈值与 strict/balanced/lax 预设

## 适用场景

- 提交前用 pre-commit hook 捕获代码问题
- 在 CI 中对 pull request 跑 AI 审查与质量门禁
- 为 AI 编码代理配置本地代码语义检索
- 跨多个仓库做符号追踪、影响分析与死代码检查

## 场景标签

`代码审查` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L11: **Cora** is a fast, native CLI for AI-powered code review and code intelligence — in your terminal, CI/CD, git hook
> L104: - 🤖 **Any model** — OpenAI, Anthropic, Groq, Ollama, Z.AI or any OpenAI-compatible API (bring your own key), or no
> L121: - 🔌 **MCP server** — 22 tools for AI coding agents (review, search, brain, debt, trace, dead code, graph query, ag

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/cora-code 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-12-11"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-12 30 → 2026-12-11 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `88c84686d0ec` · [字段定义](../../DATASET.md)*
