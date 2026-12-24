# cgaspart/opentruffle

⭐ 6 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/cgaspart/opentruffle) · 个人维护

**把家用主机变成完全本地运行、每晚自训练的私人 AI 助手**

opentruffle 将一台桌面机或 homelab 主机转为私人 AI 一体机：对话、长期记忆、嵌入、语音、自主 agent 与夜间训练全部本地运行，无云端推理。核心机制 Dream 在离线容器中用 QLoRA 自蒸馏把用户当日的纠正转为训练样本，需通过 18 项自动评估才提升适配器，可一键回滚。提供 PWA 客户端、ot CLI、OpenAI 兼容 /v1 API 与 MCP 服务器。限制：v0.1.0 为早期版本，仅在单台 Strix Halo 机器上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Dream 每夜 QLoRA 自蒸馏，18 项评估门控 + 配对 bootstrap 显著性检验后才提升适配器
- 四路记忆（FTS5 关键词、sqlite-vec 向量、实体图、时间）带完整编辑历史与信任隔离
- 自主 agent 以 rootless Podman 沙箱运行 MCP 应用，支付/安装/无人值守写入需显式审批
- 本地 CPU 语音识别与合成（sherpa-onnx），支持会议转写

## 适用场景

- 在 homelab mini-PC 上搭建不依赖云端的私人 AI 助手
- 让助手每晚从我的纠正中学习并保留可回滚的版本
- 通过 IMAP/Gmail、CalDAV、Telegram 等连接器接入日常应用
- 在无 GPU 环境下用合成沙箱体验完整系统

## 场景标签

`AI 助手` `Agent 记忆` `微调` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L25: **opentruffle** turns a single machine on your desk or in your homelab into a private, always-on personal AI applia
> L5:  Your private, always-on AI that learns while you sleep.

## 星数曲线

```mermaid
xychart-beta
    title "cgaspart/opentruffle 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-13 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `47cd21dd7dfb` · [字段定义](../../DATASET.md)*
