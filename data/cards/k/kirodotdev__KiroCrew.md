# kirodotdev/KiroCrew

⭐ 5,215 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者的持久化 agent 工作区：跨会话记忆并自我改进**

本地或远程运行的持久化开发工作区，以 Gateway 为核心组织会话、记忆、调度、审批与应用。多步任务可无人值守执行并从检查点恢复；纠正与失败沉淀为持久 lesson，重复模式合成为可复用、可编辑的 skill。桌面端、网页仪表盘、CLI 及 Slack/Discord 等入口共享同一状态，支持 MCP 服务器与 markdown skill 扩展，内置工具审批、OS 沙箱、敏感路径检查与审计等安全层。默认 agent 依赖单独安装的 kiro-cli，Apache 2.0 许可，每日匿名心跳可关闭。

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

- 会话、记忆、调度与检查点跨 Gateway 重启持久化
- 纠正与失败转为持久 lesson，重复模式合成为可编辑 skill
- 定时任务、子代理并行委派与无人值守执行
- 工具审批/OS 沙箱/凭据脱敏/审计记录的多层安全控制

## 适用场景

- 让开发任务无人值守运行，失败时从检查点恢复
- 将协作接入 Slack/Discord，从不同入口继续同一工作
- 沉淀偏好与项目上下文，让后续会话延续经验

## 场景标签

`编码 Agent` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L177:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]
> L183: selected `agent.acp_backend`; depending on that harness and workload, the

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4502 --> 5279
    line [4691, 4710, 4566, 4834, 4878, 4897, 4920, 4933, 4942, 4948, 4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215]
```

2026-11-01 4,691 → 2026-12-04 5,215（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `333dad4d0487` · [字段定义](../../DATASET.md)*
