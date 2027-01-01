# rookiestar28/ComfyUI-OpenClaw

⭐ 562 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rookiestar28/ComfyUI-OpenClaw) · 个人维护 · 中文 README

**ComfyUI 的安全加固自动化编排层，接入 8 大聊天平台**

作为 ComfyUI 自定义节点包与内嵌操作平台运行：提供 LLM 辅助节点（planner/refiner/vision/batch）、内嵌 OpenClaw 面板、独立的远程管理控制台、带 webhook/触发器/定时任务/审批/预设的 HTTP API，并支持 Discord、Telegram、WhatsApp、LINE、微信、KakaoTalk、Slack、飞书/Lark 8 个消息平台。项目以安全为核心定位，包含 fail-closed 默认配置、信任边界、多租户隔离、密钥服务端管理与验证优先的硬ening 流程。运行依赖 ComfyUI 宿主（已验证 0.43.0–0.48.0 版本兼容性）。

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

- 支持 8 个消息平台的消息机器人接入（Discord/Telegram/WhatsApp/LINE/微信/KakaoTalk/Slack/飞书）
- 安全加固设计：fail-closed 默认、信任边界划分、多租户隔离、SSRF 防护
- HTTP 自动化 API 覆盖 webhook、触发器、定时任务、审批与模型管理
- 提供远程管理控制台，支持移动端/远程浏览器操作

## 适用场景

- 为 ComfyUI 图片生成流程配置 webhook 与定时自动化任务
- 通过 Telegram/Discord 等聊天平台远程触发和接收生成结果
- 在多租户环境下隔离管理 ComfyUI 自动化部署

## 场景标签

`图像生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ComfyUI-OpenClaw is a **security-first orchestration layer** for ComfyUI that combines hardened automation APIs, emb
> L18: - **Primary artifact**: ComfyUI custom node pack
> L13: - **Now supports 8 major messaging platforms, including Discord, Telegram, WhatsApp, LINE, WeChat, KakaoTalk, Slack

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-OpenClaw 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 561 --> 564
    line [562, 563, 562, 563, 562, 562]
```

2026-12-02 562 → 2027-01-01 562（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `50aff9cb1ab5` · [字段定义](../../DATASET.md)*
