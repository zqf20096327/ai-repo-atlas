# memrohq/memro

⭐ 43 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/memrohq/memro) · [官网](https://memro.co) · 组织维护

**为多个编码 agent 提供共享记忆与文件协调的工具**

Memro 为 Claude Code、Codex、Cursor、Gemini CLI 等编码 agent 提供共享长期记忆与协调层：通过 MCP server 提供 remember/recall 两个操作，通过 hooks 在每次提示与编辑时拦截，编辑前向本地协调器声明文件占用以避免相互覆盖，规则只需说一次即可在每次提示时送达所有工具。提供三种部署：Memro Cloud、Docker 自托管、--offline 完全本地。非商业用途免费，商业使用需 Memro Cloud 或商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨工具、跨会话、跨机器的共享记忆（remember/recall，按语义与关键词检索）
- 编辑前文件声明机制，第二个 agent 会被告知谁持有文件
- npx 一条命令接入 9 种工具，提供 Python/npm/Go SDK
- --offline 模式无账号、数据不出本机、CLI 无遥测

## 适用场景

- 同时运行多个编码 agent，避免重复劳动与文件覆盖
- 让一个工具里的决策在另一个工具的下个会话被召回
- 团队多人多机器协作时共享项目记忆并保持个人记忆私密

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Memro is long-term memory and coordination for coding agents.** Run more than one coding agent and they work blin
> L40: `npx memro-cli connect` adds two things to each tool: an MCP server with `remember` and `recall`, and hooks that ru

## 星数曲线

```mermaid
xychart-beta
    title "memrohq/memro 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 44
    line [29, 30, 33, 34, 35, 36, 41, 42, 43, 43]
```

2026-12-04 29 → 2027-01-02 43（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3929d11c506c` · [字段定义](../../DATASET.md)*
