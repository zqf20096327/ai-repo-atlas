# yaojingang/jobai

⭐ 29 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yaojingang/jobai) · 个人维护 · 中文 README

**面向企业的 AI 初面招聘系统：候选人自带 AI 工作台面试，后台脱敏评分**

招聘初筛场景的 Agent 系统：候选人打开岗位专属落地页领取面试码，复制指令到自己的 AI 工作台（ChatGPT/Claude/Cursor 等），AI 按岗位面试协议完成 10 道分层追问后，经 MCP、HTTP API 或离线 JSON 粘贴三重通道提交。后台自动剥离姓名与手机号（AES-256-GCM 加密存储），交由可热插拔的评分模型多维打分并分级通知 HR。技术栈为 Node.js/TypeScript/PostgreSQL，提供 Docker Compose 快速启动、jobai CLI 零停机发布与飞书集成（可选）。默认 mock 评分模式免 Key 可体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYO-AI 初面闭环：MCP Server、HTTP API 与离线 JSON 粘贴三重提交通道
- 送审前自动脱敏剔除姓名与手机号，联系方式 AES-256-GCM 加密存储
- 多岗位中心：每岗位独立落地页、面试协议与评分规则，支持 AI 一键建岗
- jobai CLI 支持零停机发布、协议热更新与秒级回滚

## 适用场景

- 为运营/增长/产品/研发岗位批量完成 AI 初面初筛
- 考察候选人把 AI 落地成工作流的真实实战能力
- HR 团队多岗位漏斗管理并接收飞书日报通知

## 场景标签

 · 领域:企业服务/招聘

## 证据(README 行号)

> L3: > **AI-Native First-Round Recruiting & Interview Agent System**
> L22: 4. 后台自动剥离姓名与手机号后交由评分模型（DeepSeek / Claude / 任意 OpenAI 兼容网关 / Mock）进行多维打分、证据摘录与推荐分级（A / B / C / D），并实时通知招聘团队。

## 星数曲线

```mermaid
xychart-beta
    title "yaojingang/jobai 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 12 --> 30
    line [13, 14, 15, 16, 17, 24, 29, 29]
```

2026-12-10 13 → 2027-01-01 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2970e1648e04` · [字段定义](../../DATASET.md)*
