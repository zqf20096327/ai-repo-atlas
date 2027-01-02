# codecoradev/cora-code

⭐ 33 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/codecoradev/cora-code) · [官网](https://codecora.dev) · 组织维护

**开发者终端 AI 代码审查 CLI：自带 API key 即可出审查结论**

Cora 是一个 Rust 编写的单二进制 CLI，用于代码审查与代码智能：对 staged/分支/未推送变更运行 LLM 审查，同时内置无需 LLM 的规则、安全模式与密钥检测；还提供 18 语言符号索引、调用图、混合语义搜索（FTS5+本地嵌入模型+图，RRF 融合）、MCP server（23 工具）及 Claude Code 等 agent 的 hook 集成。采用 BYOK 模式，用户自备任意 OpenAI 兼容 API key；无 key 时仍可运行确定性检查。CI 通过 GitHub Action 接入，输出 SARIF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK：支持 OpenAI、Anthropic、Groq、Ollama、Z.AI 或任意 OpenAI 兼容 API，无 key 时仍可运行确定性检查
- 本地代码索引与混合语义搜索，release 二进制内含 33.5 MB 嵌入模型，无需 GPU 与 API key
- 提供 MCP server（23 工具）与 Claude Code、Hermes、pi、omp、opencode 的 hook/skill 集成
- CI 质量门禁与 SARIF 输出，可上传 GitHub Code Scanning

## 适用场景

- 在终端对暂存区或分支差异做 AI 代码审查
- PR 检查中以质量门禁和 SARIF 结果接入 CI
- 让本地 AI coding agent 通过 MCP/hook 获得语义代码检索
- 对多仓库做统一符号索引与调用链/死代码分析

## 场景标签

`代码审查` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L11: **Cora** is a fast, native CLI for AI-powered code review and code intelligence — in your terminal, CI/CD, git hook
> L104: - 🤖 **Any model** — OpenAI, Anthropic, Groq, Ollama, Z.AI or any OpenAI-compatible API (bring your own key), or no
> L121: - 🔌 **MCP server** — 23 tools for AI coding agents (review, search, brain, debt, trace, dead code, graph query, ag

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/cora-code 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-12-04 31 → 2027-01-02 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `eb7baf43403c` · [字段定义](../../DATASET.md)*
