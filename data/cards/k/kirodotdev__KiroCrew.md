# kirodotdev/KiroCrew

⭐ 5,561 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者本地/远程持久化 agent 工作区，跨会话记忆并自我改进**

面向开发工作的持久化工作区，运行在用户自有硬件（本地或远程），跨会话保留会话、记忆、计划任务与检查点。核心机制：把纠错与失败转化为持久 lessons，从重复模式合成可复用 skills；支持无人值守的长任务、定时任务、子代理并行委派。通过桌面应用、Web 仪表盘、CLI 与 Slack/Discord 接入，Gateway 将 agent 运行时与工作界面分离。默认 agent 运行在自带的 KAS 引擎上，需 Kiro 登录或 API key。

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

- 持久化会话、记忆、任务检查点，Gateway 重启后可恢复
- 自我学习（lessons）与自我演化（从重复模式合成 skills）
- 无人值守定时任务、长任务检查点执行与子代理并行委派
- 桌面/Web/CLI/Slack/Discord 多界面共享同一 Gateway 状态

## 适用场景

- 让多步开发任务无人值守跑完并从检查点恢复
- 把每天的重复工作（如汇总待审事项）设为定时任务
- 让助手记住纠错与偏好，在后续会话中沿用
- 并行派出子代理调研多个选项后汇总结论

## 场景标签

`Agent 记忆` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L182:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]
> L186: The Gateway separates where the agent runs from where you work. Each

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5094 --> 5603
    line [5136, 5155, 5188, 5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415, 5428, 5439, 5458, 5487, 5509, 5525, 5540, 5548, 5561, 5561]
```

2026-11-30 5,136 → 2026-12-29 5,561（+425）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2827b8271a0d` · [字段定义](../../DATASET.md)*
