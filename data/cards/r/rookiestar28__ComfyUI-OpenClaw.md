# rookiestar28/ComfyUI-OpenClaw

⭐ 562 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rookiestar28/ComfyUI-OpenClaw) · 个人维护 · 中文 README

**给 ComfyUI 加安全自动化 API、管理面板与聊天机器人接入的编排层**

面向 ComfyUI 的安全优先编排层：提供 Webhook/触发器/定时任务/审批/预设/改写配方等自动化 HTTP API，内置 OpenClaw 扩展面板与独立的 /openclaw/admin 远程管理控制台，支持移动端浏览器操作。集成 LLM 辅助节点（planner/refiner/vision/batch），并通过连接器支持 Discord、Telegram、WhatsApp、LINE、微信、KakaoTalk、Slack、飞书等 8 个消息平台的机器人交互与定时结果回传。项目强调 fail-closed 安全默认、信任边界划分、多租户隔离与 CI 级验证流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安全默认的 HTTP 自动化 API（webhooks、触发器、定时、审批、预设）
- 内置 OpenClaw 操作面板与独立远程管理控制台
- 8 个消息平台的机器人连接器，支持定时任务结果回传
- 多租户隔离与 fail-closed 安全姿态

## 适用场景

- 通过 Webhook 与定时任务自动化 ComfyUI 图片/视频生成流程
- 在 Telegram/飞书等聊天工具里触发并接收生成结果
- 用手机浏览器远程管理 ComfyUI 部署
- 多租户团队共享 ComfyUI 自动化服务时控制访问边界

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ComfyUI-OpenClaw is a **security-first orchestration layer** for ComfyUI that combines hardened automation APIs, emb
> L10: - **A secure-by-default HTTP API** for automation (webhooks, triggers, schedules, approvals, presets, rewrite recip
> L18: - **Primary artifact**: ComfyUI custom node pack

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-OpenClaw 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-23"]
    y-axis "stars" 558 --> 564
    line [560, 559, 561, 562, 561, 562, 563, 562, 562]
```

2026-11-24 560 → 2026-12-23 562（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ed4b1befc6a2` · [字段定义](../../DATASET.md)*
