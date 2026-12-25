# yaojingang/jobai

⭐ 24 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yaojingang/jobai) · 个人维护 · 中文 README

**给 HR 用的 BYO-AI 初面招聘系统：候选人在自己 AI 工作台完成面试**

面向企业招聘团队的一轮初面系统：候选人打开岗位落地页领取面试码，把指令复制到自己的 AI 工作台完成 10 道结构化追问，通过 MCP Server、HTTP API 或离线 JSON 粘贴三级通道提交；后台剥离姓名与手机号后交由评分模型打分并分级 A/B/C/D。支持多岗位配置、AI 一键生成岗位页与面试协议、PDF 简历初筛、飞书登录与通知、jobai CLI 零停机发布。Docker Compose 快速启动，默认 mock 评分模式，Node.js >= 24。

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

- BYO-AI 三级提交通道（MCP / HTTP 自动提交 / 离线 JSON 粘贴）
- 送审评分前自动脱敏（AES-256-GCM 加密联系方式）
- 多供应商模型路由：DeepSeek、Claude、OpenAI 兼容网关、Mock
- AI 一键生成岗位说明、10 题面试协议与前台页面

## 适用场景

- 让候选人在自己的 AI 工作台完成 10-15 分钟结构化初面
- 多岗位招聘的统一管理与脱敏 AI 评分
- 用飞书机器人接收约面通知与日报推送

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: > **AI-Native First-Round Recruiting & Interview Agent System**
> L22: 4. 后台自动剥离姓名与手机号后交由评分模型（DeepSeek / Claude / 任意 OpenAI 兼容网关 / Mock）进行多维打分、证据摘录与推荐分级（A / B / C / D），并实时通知招聘团队。
> L43:  - 后台「系统设置 → 模型配置」支持热插拔多供应商（DeepSeek、Anthropic Claude、OpenAI 兼容聚合网关），支持按任务（初面评分 / 简历初筛 / AI 建岗）独立路由。

## 星数曲线

```mermaid
xychart-beta
    title "yaojingang/jobai 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 25
    line [13, 14, 15, 16, 17, 24]
```

2026-12-10 13 → 2026-12-25 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `48e015e367c4` · [字段定义](../../DATASET.md)*
