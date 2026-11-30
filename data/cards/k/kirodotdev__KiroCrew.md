# kirodotdev/KiroCrew

⭐ 5,136 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者的持久化 AI 代理工作区，跨会话持续运行**

在本地或远程硬件上持续运行的 AI 代理工作区：会话、记忆、计划任务与检查点跨 Gateway 重启保留，纠正与失败可沉淀为 lessons，重复模式可合成为可复用 skills。提供桌面应用、Web 仪表盘、CLI 及 Slack/Discord 接入面；长任务可无人值守分步执行并按检查点恢复，支持派生子代理并行工作。默认代理运行于 kiro-cli（需单独安装登录），通过 ACP 后端选择 harness，支持 MCP 工具扩展。Apache 2.0 许可。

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

- 跨会话持久化：会话、记忆、计划与检查点在 Gateway 重启后保留
- 自学习/自进化机制：corrections 沉淀为 lessons，重复模式合成可编辑 skills
- 无人值守执行：定时任务、webhook 触发、子代理并行委托与检查点恢复
- 多接入面：桌面应用/Web 仪表盘/CLI/Slack/Discord，支持 MCP 工具扩展

## 适用场景

- 把迁移等长任务交给代理无人值守执行，测试失败即停
- 定时让代理汇总待评审的开放工作并推送到消息渠道
- 让代理的纠正与项目上下文跨会话累积留存
- 从桌面端发起工作，之后在 CLI 或 Slack 继续同一会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L127: Most agent sessions end when the chat closes. Kiro Crew runs continuously on
> L181: The Gateway separates where the agent runs from where you work. Each

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4509 --> 5193
    line [4602, 4626, 4643, 4665, 4691, 4710, 4566, 4834, 4878, 4897, 4920, 4933, 4942, 4948, 4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136]
```

2026-10-28 4,602 → 2026-11-30 5,136（+534）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ce9fa4e0aa48` · [字段定义](../../DATASET.md)*
