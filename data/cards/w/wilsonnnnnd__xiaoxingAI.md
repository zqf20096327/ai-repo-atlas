# wilsonnnnnd/xiaoxingAI

⭐ 58 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/wilsonnnnnd/xiaoxingAI) · 个人维护

**Gmail 工作流驱动的 AI SaaS 应用：处理邮件、追踪用量与成本**

一个生产风格的 AI SaaS 应用，围绕 Gmail 驱动的工作流构建：包含公开营销首页、登录后的用户仪表盘与管理员仪表盘三套界面，集成 Gmail（每用户 OAuth、worker 轮询执行）与 Telegram 机器人通知。每次 AI 请求记录所用模型、token 与估算成本，写入 ai_usage_analytics，定价表可通过环境变量与后台 UI 配置。技术栈为 FastAPI 后端、React 前端，需 Python 3.11+、Node 24 LTS、PostgreSQL，Redis 推荐使用，LLM 凭据取决于部署模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按请求记录模型、token 与估算成本的 AI 用量分析
- 每用户 OAuth 的 Gmail 处理管线与 worker 轮询执行
- 用户/管理员双角色仪表盘与基于邀请的注册管理
- 可通过环境变量与管理后台编辑的定价表

## 适用场景

- 为团队搭建 Gmail 邮件自动化处理工作流
- 集中追踪 AI 调用的用量与成本并出账
- 通过 Telegram 接收通知与交互流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Xiaoxing AI is a production-style AI SaaS application for Gmail-driven workflows.
> L16: - Gmail processing pipeline with per-user OAuth and worker execution
> L28: - AI usage tracking with per-request model, token, and estimated-cost analytics

## 星数曲线

```mermaid
xychart-beta
    title "wilsonnnnnd/xiaoxingAI 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-26 57 → 2026-12-25 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b3058b44783c` · [字段定义](../../DATASET.md)*
