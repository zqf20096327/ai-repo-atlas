# rookiestar28/ComfyUI-OpenClaw

⭐ 563 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rookiestar28/ComfyUI-OpenClaw) · 个人维护

**ComfyUI 的安全自动化编排层，支持8大消息平台触发**

面向 ComfyUI 的扩展节点包与嵌入式运维平台：提供 LLM 辅助节点（planner/refiner/vision/batch）、内置 OpenClaw 面板、独立远程管理控制台、默认安全加固的 HTTP API（webhook、触发器、定时任务、审批、预设、模型管理），并接入 Discord、Telegram、WhatsApp、LINE、微信、KakaoTalk、Slack、飞书/Lark 共 8 个消息平台。项目以安全为设计重点，包含控制面拆分架构、信任边界、密钥服务端管理与 CI 验证流程。维护方式以 ADR 决策记录约束产品边界。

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

- ComfyUI 自定义节点包 + 嵌入式运维平台双形态
- 8 个消息平台连接器，支持审批与定时回调投递
- 安全加固：fail-closed 默认、SSRF 校验、密钥服务端管理
- Parameter Lab 参数实验与版本化状态目录

## 适用场景

- 通过 Telegram/Slack 等聊天平台远程触发和审批 ComfyUI 工作流
- 以 webhook 与定时任务方式将 ComfyUI 接入自动化流水线
- 在移动端浏览器上管理 ComfyUI 部署与运行状态

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: ComfyUI-OpenClaw is a **security-first orchestration layer** for ComfyUI that combines hardened automation APIs, emb
> L7: - **LLM-assisted nodes** (planner/refiner/vision/batch variants)
> L10: - **A secure-by-default HTTP API** for automation (webhooks, triggers, schedules, approvals, presets, rewrite recip

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-OpenClaw 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-26", "2026-12-27"]
    y-axis "stars" 560 --> 564
    line [562, 561, 562, 563, 562, 563, 563]
```

2026-11-28 562 → 2026-12-27 563（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cb11fc9fdca5` · [字段定义](../../DATASET.md)*
