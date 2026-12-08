# kirodotdev/KiroCrew

⭐ 5,253 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者的持久化 AI 工作区：跨会话记忆、无人值守持续运行**

本地或远程自托管的开发工作区，核心是 Gateway 架构：会话、记忆、调度、审批与应用状态存于 Gateway 主机，桌面端、Web 仪表盘、CLI 与 Slack/Discord 等入口共用同一运行时。任务以检查点方式长期执行，失败重试后可恢复；纠错与失败转化为持久 lessons，重复模式合成为可复用技能。默认 agent 通过 ACP 运行时接 `kiro-cli`，需单独安装登录。提供桌面安装包、一行安装脚本、Docker 镜像与源码构建四种方式，内置工具审批、OS 沙箱与审计等安全层。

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

- 会话、记忆、调度与检查点跨 Gateway 重启持久保留
- 纠错/失败转为 lessons，重复模式合成可编辑技能
- 定时任务与 webhook 事件可无人值守运行，无需模型调用也可执行确定性脚本
- 多入口共享同一 Gateway：桌面/Web/CLI/Slack/Discord

## 适用场景

- 让迁移实现等长任务在检查点守护下无人值守跑完
- 工作日定时总结待评审事项并推送到消息渠道
- 并行派发多个隔离 subagent 研究方案再汇总

## 场景标签

`编码 Agent` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L177:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]
> L181: The Gateway separates where the agent runs from where you work. Each

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4793 --> 5294
    line [4834, 4878, 4897, 4920, 4933, 4942, 4948, 4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235, 5242, 5253, 5253]
```

2026-11-08 4,834 → 2026-12-08 5,253（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `91c123745be3` · [字段定义](../../DATASET.md)*
