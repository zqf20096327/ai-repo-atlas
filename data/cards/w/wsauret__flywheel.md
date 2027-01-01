# wsauret/flywheel

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wsauret/flywheel) · [官网](https://flywl.sh) · 个人维护

**在已有订阅上运行多智能体编码团队的终端/浏览器/手机客户端**

面向开发者的开源编码 Agent 工具：给一个任务后可派出多个 Agent 并行在真实代码上尝试方案、互相核查、汇总报告。核心机制包括多订阅账号接入与配额用尽时自动切换到同模型的下一个账号、后台服务使任务在终端关闭或崩溃后继续、会话记录检索代替长上下文、按角色指定不同模型，以及可保存为 skill 的可重复流程。提供终端、浏览器、手机客户端与 VS Code 扩展，支持 SSH 连接远程机器。声明为 0.x 早期软件，非沙箱，不安全代码建议在容器/虚拟机中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多账号配额切换：账号用尽时回合自动续接在下一账号，等待配额重置可自主继续
- 后台服务运行任务，终端关闭、崩溃或更新后任务自行恢复
- 基于会话记录检索回答历史问题，上下文压缩前写入检查点
- 同一会话可从终端、浏览器、手机（/remote 扫码，端到端加密）跟进

## 适用场景

- 在已付费的 Claude/ChatGPT/Copilot 等订阅上并行运行多个编码 Agent
- 用多个账号规避单一订阅的用量限制
- 在服务器上跑任务，笔记本关机后任务继续
- 长会话中回溯此前的错误与决策原因

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Flywheel is an open-source coding agent for your terminal, browser, phone, and VS Code. Give it a job, and it can pu
> L41: Connect Claude, ChatGPT, GitHub Copilot, SuperGrok, OpenCode Go, or OMP Pass, with several accounts if you have the

## 星数曲线

```mermaid
xychart-beta
    title "wsauret/flywheel 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-03 19 → 2027-01-01 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8663e9ce25a2` · [字段定义](../../DATASET.md)*
