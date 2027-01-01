# h4rcakedv/muse2gate

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/h4rcakedv/muse2gate) · 个人维护

**自托管网关：将 Muse 账号接入 WhatsApp/Telegram 等 11 个聊天渠道**

以本地服务形式运行的网关，将已登录的 Muse 账号桥接到 WhatsApp Cloud API、Telegram、Discord、Slack、QQ 等 11 个聊天平台，以及自有 Web 控制台和聊天页面。提供兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages 的 API 端点、ACP v1 桥接供 IDE 连接、多账号按渠道或 API key 分配、服务端自动批准 Muse 审批卡（基于按站点/动作/聊天配置的可信规则，结账卡永不自动批准）、出站代理与日志导出。README 明确声明非 Meta/Muse 官方产品，依赖上游协议，可能随协议变更失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桥接 11 个聊天平台：QQ、Telegram、Discord、Slack、Matrix、WhatsApp、LINE 等
- 提供兼容 OpenAI 与 Anthropic 的 API 端点（/v1）及 ACP v1 桥接
- 服务端自动批准审批卡：YOLO 模式或按站点/动作/聊天的可信规则，结账与购买卡永不自动批准
- Web 控制台支持印尼语/英语、多账号分配、出站代理与在线更新

## 适用场景

- 用自己的 Muse 账号在 Telegram/WhatsApp 等平台上回复消息
- 让已有支持 OpenAI API 的应用改为调用本地 Muse 网关
- 为长期运行的 Muse 任务配置审批卡自动通过规则
- 在 IDE 中通过 ACP 连接本地 Muse 会话

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Gateway self-hosted buat nyambungin Muse ke WhatsApp, Telegram, web, dan API kompatibel OpenAI &amp; Anthropic.
> L23: Intinya muse2gate itu jembatan biar Muse bisa diakses dari luar aplikasi Muse. Yang jawab tetap Muse dari akun kamu
> L48: - API kompatibel OpenAI Chat Completions dan Responses, API kompatibel Anthropic Messages, sesi logis, upload file 

## 星数曲线

```mermaid
xychart-beta
    title "h4rcakedv/muse2gate 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 38
    line [23, 28, 29, 32, 33, 34, 35, 36, 37, 37]
```

2026-12-20 23 → 2027-01-01 37（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `08580cc9bb41` · [字段定义](../../DATASET.md)*
