# h4rcakedv/muse2gate

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/h4rcakedv/muse2gate) · 个人维护

**自托管网关：将 Muse 接入 WhatsApp/Telegram/Web/API**

以单一本地服务形式运行，将已认证的 Muse 账号桥接到多个渠道：WhatsApp Cloud API、Telegram 机器人、Discord/Slack/LINE 等 11 个聊天平台，以及兼容 OpenAI 和 Anthropic `/v1` 的 API。内置 Web 控制台，支持多账号管理、5 种状态的账号状态雷达、配额监控和 7 天统计。服务器端处理审批卡片，支持 YOLO 模式、可信站点/操作/会话规则和采购保护。基于 Python 3.11+ 和 Node 22+ 构建，可通过 Docker Compose 或源码运行。README 声明其未与 Meta 关联，且使用非官方渠道，可能随时失效。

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

- 兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages 的 /v1 API
- 服务器端 auto-approve：YOLO 模式、trusted_sites/actions/chats 规则与采购保护
- 支持 11 个聊天平台转发与多账号会话隔离/配额监控
- AES-256-GCM + Scrypt 加密备份与 Web 控制台在线更新

## 适用场景

- 在 Telegram/WhatsApp 中使用自己的 Muse 账号回复对话
- 让第三方工具经由兼容 OpenAI/Anthropic 的本地 API 调用 Muse
- 多账号场景下集中监控配额并自动化审批流程

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Gateway self-hosted untuk menghubungkan Muse ke WhatsApp, Telegram, konsol web, dan API yang kompatibel dengan Open
> L29: - **API Kompatibel OpenAI & Anthropic** agar aplikasi, bot, atau alat pihak ketiga dapat memanggil Muse menggunakan
> L64: - **API kompatibel OpenAI** (Chat Completions & Responses) dan **Anthropic** (Messages), sesi logis, unggah berkas 

## 星数曲线

```mermaid
xychart-beta
    title "h4rcakedv/muse2gate 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 38
    line [23, 28, 29, 32, 33, 34, 35, 36, 37, 37]
```

2026-12-20 23 → 2027-01-02 37（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a91143e1a1a1` · [字段定义](../../DATASET.md)*
