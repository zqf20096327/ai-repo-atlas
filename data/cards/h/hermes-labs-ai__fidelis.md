# hermes-labs-ai/fidelis

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/hermes-labs-ai/fidelis) · [官网](https://hermes-labs.ai/fidelis) · 组织维护

**给编码 agent 用的本地记忆库：存笔记、检索原文**

本地优先的记忆服务：开发者与 agent 将笔记存于本机，通过嵌入检索返回原始文本片段及记录 ID，并支持记录带日期的更正链与历史文本恢复。默认召回仅用本地嵌入，不调用生成式模型。以 PyPI 包发布，含 CLI（demo/init/doctor/store/query/mcp）与常驻后台服务（macOS launchd、Ubuntu systemd），提供 6 个 MCP 工具接入 Codex、Claude Code、Gemini CLI 等 MCP 客户端，附带 LongMemEval-S 等基准复现示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索返回原始文本与记录 ID，可核查更正链
- 默认本地嵌入召回，无生成式模型调用
- 提供 6 个 MCP 工具，支持 Codex/Claude Code/Gemini CLI 接入
- 附 LongMemEval-S 匹配基准与回放示例

## 适用场景

- 给编码 agent 添加本地长期记忆
- 决策记录变更后仍可找回历史原文
- 在本地基准上检验记忆检索的准确性与弃答行为

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Open-source local memory for developers and their agents. Store notes on your
> L105: ## Connect an agent
> L147: The six tools are `fidelis_recall`, `fidelis_store`, `fidelis_correct`,

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/fidelis 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-12", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0b8c76af2458` · [字段定义](../../DATASET.md)*
