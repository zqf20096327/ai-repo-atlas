# mvplab-ai/agentdream

⭐ 45 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mvplab-ai/agentdream) · [官网](https://agentdream.dev) · 组织维护

**给 AI agent 做“睡眠期”记忆整理的 CLI/库/MCP 服务**

读取 agent 现有记忆存储（markdown/JSON/SQLite）与近期会话记录，生成一份重新组织的新存储与报告：合并重复条目、以 transcript 引证修正过期或错误笔记、提炼跨会话规律。默认用确定性规则无需模型，可选 Ollama/LM Studio/vLLM 本地模型或 Anthropic/OpenAI API 后端。输入存储只读，报告经人工审阅后选择性接受或回滚。以 Python 包提供 CLI/库/MCP server 及 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则后端离线可用，LLM 不可达时自动回退
- 每处修改带 transcript 文件行引证，可选择性接受/部分接受/撤销
- 读取 Claude Code 会话、OpenAI 风格 JSON 等多种 transcript 格式
- 提供 Claude Code 插件与 /dream skill 集成

## 适用场景

- 清理长期运行 agent 记忆中的重复与过期笔记
- 用会话证据核对 agent 记忆中的错误事实
- 从历史会话中提炼用户偏好与工作流模式

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Sleep-time memory consolidation ("dreaming") for any agent and any model — local-first, reviewable, zero dependenc
> L170: |**agentdream**|Sleep-time consolidation CLI / library / MCP server|Your machine (stdlib-only; optional local or A
> L202: |OpenAI-compatible|`openai`, `ollama`, `lmstudio`, `vllm`|`OPENAI_API_KEY` for api.openai.com; nothing for local s

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/agentdream 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 17 --> 47
    line [19, 21, 24, 33, 34, 37, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-28 19 → 2026-12-20 45（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `06a9cf67d2e8` · [字段定义](../../DATASET.md)*
