# hermes-labs-ai/fidelis

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/hermes-labs-ai/fidelis) · [官网](https://hermes-labs.ai/fidelis) · 组织维护

**为编码 agent 提供本地记忆：检索笔记原文并追溯带日期的更正**

开源本地记忆库，存储笔记后返回决策背后的原文措辞与记录 ID，支持记录更正并查看历史。默认检索用本地嵌入、无生成式模型调用，依赖本地 Ollama 嵌入模型，macOS/Ubuntu 提供 launchd/systemd 后台服务安装，Python 3.10+、PyPI 分发。通过 MCP 桥接接入 Codex、Claude Code、Gemini CLI 等客户端，提供六个工具（recall/store/correct/get/recent/health），并附 LongMemEval-S 等基准复现材料。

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

- 检索返回原始片段与记录 ID，支持带日期的更正链
- 默认本地嵌入检索，无生成式模型调用
- MCP 六工具接入 Codex/Claude Code/Gemini CLI，可只读限权
- 提供冻结基准与 LongMemEval-S 对比复现材料

## 适用场景

- 让编码 agent 按原文引用历史决策依据
- 决策变更时记录更正并核对历史
- 长笔记中查找某条结论的准确措辞

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Fidelis is open-source local memory that helps developers and their agents
> L123: before your first recall. An MCP registration launches a bridge to that service
> L192: Default recall uses local embeddings with no generative model call. Your

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/fidelis 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-29"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-30 25 → 2026-12-29 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `91541f7068f3` · [字段定义](../../DATASET.md)*
