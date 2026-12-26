# ljchang/mecha

⭐ 12 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ljchang/mecha) · [官网](https://docs.mecha-factory.ai) · 个人维护

**面向本地开源模型的个人助理 agent 运行框架**

用 Rust 编写的 agent harness，将本地开源权重模型接入个人助理场景：提供 provider 无关的 agent 循环、MCP 工具接入、路径隔离（path jail）与提示注入联锁、沙箱 shell、cron 定时触发器，以及按工具调用轨迹打分的 eval 机制。面向学术工作者处理邮件、日程、审稿邀请等日常事务。安全模型是设计中心：私数据与不可信内容同时在场时拒绝外发，发送操作走草稿审核（outbox）。默认本地模型，也可经 ANTHROPIC_API_KEY 使用托管模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化防提示注入：私数据与第三方内容同时在场时外发调用被拒，污点跟随会话
- 发送操作强制草稿审核（outbox），覆盖不知情的第三方 MCP 工具
- mecha eval 按工具调用轨迹打分，支持 verify 命令、session replay 与 pass^k 报告
- 邮件/日历/知识图谱等个人上下文经 MCP 接入，接入新数据源只需配置

## 适用场景

- 让本地模型读取邮件日历代为处理学术行政事务
- 夜间无人值守运行定时任务并次日审核草稿
- 对模型在 agent 循环中的工具调用可靠性做评测

## 场景标签

`Agent 框架` `AI 助手` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L103: |`mecha-core`|The library: the loop, tools, MCP client, sessions, security. Knows nothing about any CLI or applica
> L117: Personal context is wired in over MCP, which is what keeps it open-ended:

## 星数曲线

```mermaid
xychart-beta
    title "ljchang/mecha 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-18 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `78282219b2e9` · [字段定义](../../DATASET.md)*
