# kirodotdev/KiroCrew

⭐ 5,614 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kirodotdev/KiroCrew) · [官网](https://kiro.dev/crew/) · 组织维护

**开发者可自托管的持久化 agent 工作区，跨会话记忆并持续运行**

一个开源的开发工作区，运行在用户自己的硬件（本地或远程）上：Gateway 管理会话、记忆、调度、审批与应用，agent 会话通过可选的 ACP 后端执行。任务可无人值守运行、按计划定时执行、以心跳监控系统；纠错与失败会固化为 lessons，重复模式会合成可复用技能。支持桌面应用、Web dashboard、CLI 以及 Slack/Discord 等消息面接入，内置工具审批、OS 沙箱、敏感路径检查等安全层。默认 agent 使用自带引擎与 Kiro 登录，也支持其他已验证的 ACP harness。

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

- 持久化会话与记忆，Gateway 重启后可恢复，任务带检查点
- 自学习（corrections→lessons）与自进化（模式→可复用技能）
- 定时/无人值守任务、子代理并行委派、MCP 工具扩展
- 桌面/Web/CLI/Slack/Discord 多面接入同一 Gateway 状态

## 适用场景

- 给一个迁移计划让 agent 带检查点地无人值守执行
- 按计划定时运行 agent 任务或确定性脚本并推送结果
- 在桌面、终端和 Slack/Discord 之间延续同一开发工作

## 场景标签

`Agent 框架` `Agent 记忆` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Kiro Crew is an open source development workspace that runs locally or remotely on
> L187:     A["Agent sessions<br/>ACP runtime · selected harness · MCP tools · models"]
> L191: The Gateway separates where the agent runs from where you work. Each

## 星数曲线

```mermaid
xychart-beta
    title "kirodotdev/KiroCrew 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5176 --> 5644
    line [5215, 5235, 5242, 5253, 5272, 5296, 5308, 5324, 5335, 5341, 5361, 5381, 5409, 5415, 5428, 5439, 5458, 5487, 5509, 5525, 5540, 5548, 5561, 5583, 5593, 5605, 5605]
```

2026-12-04 5,215 → 2027-01-02 5,605（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `17f72688ead5` · [字段定义](../../DATASET.md)*
