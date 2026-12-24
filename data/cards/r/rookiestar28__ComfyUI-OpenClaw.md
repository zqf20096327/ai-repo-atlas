# rookiestar28/ComfyUI-OpenClaw

⭐ 562 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rookiestar28/ComfyUI-OpenClaw) · 个人维护

**给 ComfyUI 加安全自动化 API、管理面板与 8 平台消息机器人**

一个面向 ComfyUI 的安全优先编排层，以自定义节点包为核心产物，同时提供内嵌操作面板、远程管理控制台、安全默认的 HTTP API（webhook、触发器、定时任务、审批、预设、模型管理器）。支持 Discord、Telegram、WhatsApp、LINE、微信、KakaoTalk、Slack、飞书/Lark 8 个消息平台的接入与定时结果投递。项目强调安全边界：路由治理、控制面拆分、密钥服务端保管、多租户隔离、供应链与依赖加固，并随版本更新维护对特定 ComfyUI/前端版本的主机兼容性验证。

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

- 安全默认的 HTTP 自动化 API（webhook、触发器、计划任务、审批、预设）
- 支持 Discord/Telegram/WhatsApp/LINE/微信/KakaoTalk/Slack/飞书 8 个消息平台
- LLM 辅助节点（planner/refiner/vision/batch 变体）
- 控制面拆分架构与 fail-closed 安全姿态、多租户隔离

## 适用场景

- 通过消息平台远程触发和接收 ComfyUI 生成任务结果
- 为 ComfyUI 搭建带审批与调度能力的生产级自动化流程
- 移动端/远程浏览器管理 ComfyUI 运行状态

## 场景标签

`图像生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ComfyUI-OpenClaw is a **security-first orchestration layer** for ComfyUI that combines hardened automation APIs, emb
> L7: - **LLM-assisted nodes** (planner/refiner/vision/batch variants)
> L18: - **Primary artifact**: ComfyUI custom node pack

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-OpenClaw 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-24"]
    y-axis "stars" 558 --> 564
    line [559, 561, 562, 561, 562, 563, 562, 562]
```

2026-11-25 559 → 2026-12-24 562（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ca5477e956a8` · [字段定义](../../DATASET.md)*
