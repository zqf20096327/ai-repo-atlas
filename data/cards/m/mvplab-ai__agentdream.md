# mvplab-ai/agentdream

⭐ 48 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mvplab-ai/agentdream) · [官网](https://agentdream.dev) · 个人维护

**给 AI agent 做 sleep-time 记忆整理的 CLI/库/MCP 服务器**

读取 agent 已有的记忆存储（markdown 文件夹、JSON/JSONL、SQLite 等）与会话转录，生成新的重组存储与报告：合并重复条目、以转录证据修正过期或错误笔记、归纳反复出现的偏好与工作流。输入存储只读，输出先暂存，用户审核 diff 后选择性接受，接受前自动备份。默认确定性规则后端无需模型与网络，可切换 Anthropic、OpenAI 兼容 API、Ollama/LM Studio/vLLM 或 Claude Code 登录；模型不可用时回退到规则引擎。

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

- 记忆整理流程：合并重复、替换过期值、带 file:line 引用修正笔记、归纳 insights
- 输入存储只读，输出暂存待审，支持选择性接受与恢复备份
- 确定性规则后端离线可用，LLM 后端失败时自动回退
- 提供 CLI、库与 MCP 服务器三种形态，含 check 命令可作为 CI 步骤

## 适用场景

- 整理 Claude Code 等编程 agent 的 CLAUDE.md/记忆目录
- 修复长期运行 agent 中过期或错误的记忆笔记
- 在 CI 中检查记忆存储中的重复与失效命令

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Sleep-time memory consolidation ("dreaming") for any agent and any model — local-first, reviewable, zero dependenc
> L182: |**agentdream**|Sleep-time consolidation CLI / library / MCP server|Your machine (stdlib-only; optional local or A
> L213: |Anthropic Messages API|`anthropic`|`ANTHROPIC_API_KEY`|Default model `claude-sonnet-5-5`; `--model` to change. st

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/agentdream 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 32 --> 49
    line [33, 34, 37, 40, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-12-03 33 → 2027-01-01 48（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dd4561d92661` · [字段定义](../../DATASET.md)*
