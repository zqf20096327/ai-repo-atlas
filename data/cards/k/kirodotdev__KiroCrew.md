# kirodotdev/KiroCrew

⭐ 5,381 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者本地/远程运行的持久化 agent 开发工作区**

运行在本机或自有远程硬件上的开源开发工作区：会话、记忆、计划任务与检查点跨 Gateway 重启持久保存；纠错与失败固化为可编辑的 lessons，重复模式沉淀为可复用 skills。任务以检查点方式无人值守执行，支持定时任务、消息事件触发与并行子代理委派。提供桌面应用、Web 控制台、CLI 与 Slack/Discord 接入面，默认 agent 经 KAS 引擎或 kiro-cli 中继运行，含审批、OS 沙箱与凭据脱敏等安全控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话/记忆/调度跨重启持久，任务从检查点恢复
- 纠错与失败转为 durable lessons，重复模式合成为 skills
- 桌面应用、Web 控制台、CLI 与 Slack/Discord 共享同一 Gateway 状态
- MCP 服务器、markdown skills 与 hooks 扩展工具

## 适用场景

- 把多步迁移/重构任务交给 agent 无人值守执行并逐步校验
- 定时聚合待审工作并推送到 Slack/Discord
- 让纠正与经验在多次开发会话之间累积复用

## 场景标签

`编码 Agent` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L158: |**Long-running tasks**|Give Kiro Crew a task spec and walk away. It plans steps, executes them, validates results
> L180:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4918 --> 5401
    line [4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361]
```

2026-11-17 4,958 → 2026-12-16 5,361（+403）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e4878e1c2de2` · [字段定义](../../DATASET.md)*
