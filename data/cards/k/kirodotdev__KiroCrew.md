# kirodotdev/KiroCrew

⭐ 5,439 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**可自学习、跨会话延续的开发工作区，本地运行多 agent 任务**

开源的持久化开发工作区，可运行在本地或远程自有硬件上。核心机制包括：会话、记忆与任务检查点跨 Gateway 重启保留；纠正与失败记录转化为持久 lessons；重复模式合成可复用 skills。多步任务可无人值守运行并从检查点恢复，支持定时/周期任务与 webhook 触发。通过桌面应用、Web 仪表盘、CLI 或 Slack/Discord 访问；默认 agent 运行于 KAS 引擎（内置或 kiro-cli），支持 ACP 后端、MCP 工具扩展、子 agent 委派，并提供工具审批、OS 沙箱等安全层。面向需要持续运转的开发者与团队。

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

- 持久会话、记忆、定时任务跨重启保留
- 自学习 lessons 与自进化 skills，可查看与编辑
- 无人值守长任务：计划、执行、验证、重试、检查点恢复
- 多入口接入：桌面应用/仪表盘/CLI/Slack/Discord，支持 MCP 工具扩展

## 适用场景

- 让迁移计划等长任务在检查点机制下无人值守执行
- 设定每天定时汇总待办并通过消息渠道推送
- 并行派发多个子 agent 研究方案再汇总结果
- 让工作区记住团队偏好并在后续会话中延续

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L39: always-on servers, or a build from source. The default agent runs on KAS,
> L163: |**Extensible tools**|Add MCP servers, markdown skills, and hooks without changing the core runtime.|

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4985 --> 5480
    line [5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415, 5428, 5439]
```

2026-11-22 5,026 → 2026-12-21 5,439（+413）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `96f1c39375d3` · [字段定义](../../DATASET.md)*
