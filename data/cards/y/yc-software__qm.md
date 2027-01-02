# yc-software/qm

⭐ 16,754 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yc-software/qm) · [官网](https://labs.ycombinator.com/qm) · 组织维护

**团队自托管的 Slack/Web 多人 agent 运行框架**

面向团队的多人 agent harness：成员在 Slack 或 Web 应用中向 agent 发消息以运行代码、查询已连接工具、发布内部 Web 应用及执行定时/webhook 触发的后台任务。每个人、频道、群聊与 bot 获得隔离 scope（记忆、文件、权限、crons 与按需 sandbox），Postgres 存储会话记录与状态，模型调用指向自选 provider。核心经 Node/Fastify 运行，通过 Pi 多 provider agent loop 调用模型；支持 AWS/Render/Fly.io 等部署目标、MCP 连接器、三级安全姿态与命令审批，并可通过 Ollama 运行本地模型。README 声明其为早期实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 22,21 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- 每个 scope 隔离的记忆、文件、权限、crons 与按需 sandbox
- Slack 与 Web 双入口，身份与记录跨界面保持
- 三级安全姿态（Strict/Auto/Dangerous）与工具审批、内容筛查策略
- 支持 AWS/Render/Fly.io/DigitalOcean 等多种部署目标与 Ollama 本地模型

## 适用场景

- 团队在 Slack 中让 agent 跑代码、查询工具、处理收件箱分诊
- 在自己的云和自己的模型密钥下自托管常驻 agent
- 为仓库跑测试、处理 PR 等定时或 webhook 触发的后台工作
- 让 agent 构建并发布供内部使用的 Web 应用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A multiplayer agent harness for teams in Slack and on the web.**
> L80: Every turn runs through a headless core backed by Postgres (sessions, memory, run queue, and durable state). Core r
> L136: **Limitations:** QM is early, experimental software. Scope isolation, approvals, and screening are defense in dept

## 星数曲线

```mermaid
xychart-beta
    title "yc-software/qm 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16146 --> 16809
    line [16201, 16257, 16353, 16414, 16505, 16574, 16595, 16600, 16610, 16620, 16634, 16644, 16659, 16671, 16681, 16688, 16696, 16701, 16707, 16714, 16717, 16721, 16738, 16746, 16754, 16754]
```

2026-12-04 16,201 → 2027-01-02 16,754（+553）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a69bb965256b` · [字段定义](../../DATASET.md)*
