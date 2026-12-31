# jo-inc/pi-mem

⭐ 84 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jo-inc/pi-mem) · [官网](https://www.npmjs.com/package/@jo-inc/pi-mem) · 个人维护

**为 pi 等 AI 编码 agent 提供纯 Markdown 持久记忆的工具**

pi-mem 是面向 pi 编码 agent 的记忆扩展：在 ~/.pi/agent/memory/ 目录下以纯 Markdown 文件维护长期记忆、每日日志、便签与笔记，提供 memory_write/read/search、scratchpad 等工具供模型调用，并通过可配置的上下文注入模式（system/bootstrap/full/off）将记忆按约 3K token 的限额注入提示词，保持前缀可缓存。可选开启会话谱系追溯与仪表盘摘要。同一记忆目录可经无依赖 MCP server 供 Claude Code 读写，需 Node 23.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 文件存储长期记忆、每日日志、便签与笔记
- 四种上下文注入模式，MEMORY.md 压缩至约 3K token 并保持提示词前缀可缓存
- 无依赖 MCP server 使 Claude Code 读写同一记忆目录
- 可选 git 自动提交与会话谱系追溯（默认关闭）

## 适用场景

- 让 pi 编码 agent 跨会话记住决策、偏好与持久事实
- 在 Claude Code 与 pi 之间共享同一份记忆文件
- 用每日日志和便签管理待办与上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  pi-mem
> L8:  surprisingly useful daily memory for the pi coding agent
> L97: ## Using with Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/pi-mem 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 81 --> 85
    line [82, 83, 84, 83, 84, 84]
```

2026-12-02 82 → 2026-12-31 84（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `df41a01748d1` · [字段定义](../../DATASET.md)*
