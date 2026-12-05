# kirodotdev/KiroCrew

⭐ 5,235 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者的持久化 AI agent 工作区：跨会话记忆与自演化技能**

一个本地或远程运行的开源开发工作区，由 Gateway 管理会话、记忆、调度、审批与后台任务；agent 会话通过 ACP 后端驱动，默认 harness 为 kiro-cli。核心机制包括把纠正与失败固化为 lessons、将重复模式合成可复用 skills、无人值守的定时任务、子 agent 并行委托，以及工具审批、OS 沙箱与审计等多层安全控制。可通过桌面应用、Web 面板、CLI 或 Slack/Discord 接入。默认 agent 需单独安装 kiro-cli 并登录。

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

- 跨会话持久化：会话、记忆、调度与任务检查点在 Gateway 重启后保留
- 自学习与自演化：corrections/failures 变为 lessons，重复模式合成可编辑 skills
- 多入口接入：桌面应用、Web dashboard、CLI、Slack/Discord
- 多层安全：工具审批、OS 沙箱、敏感路径检查、凭证脱敏、审计

## 适用场景

- 把多步开发任务交给后台 agent 无人值守执行并断点续跑
- 定时任务（如每个工作日汇总待评审工作）投递到指定渠道
- 并行子 agent 调研多个方案并汇总取舍
- 通过 Slack/Discord 继续桌面端未完成的工作

## 场景标签

`编码 Agent` `Agent 记忆` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L174: flowchart TD
> L177:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 4500 --> 5301
    line [4710, 4566, 4834, 4878, 4897, 4920, 4933, 4942, 4948, 4958, 4974, 4986, 5006, 5020, 5026, 5038, 5059, 5085, 5099, 5112, 5125, 5136, 5155, 5188, 5215, 5235]
```

2026-11-02 4,710 → 2026-12-05 5,235（+525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c607e6fda561` · [字段定义](../../DATASET.md)*
