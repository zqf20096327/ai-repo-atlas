# ansh1325/OutboundOS

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ansh1325/OutboundOS) · 个人维护

**自托管冷邮件外联系统：多收件箱轮询、送达率防护与 AI 回复**

基于 FastAPI、asyncio 与 SQLite WAL 的自托管外联引擎，在桌面工作站或低价 Linux VPS 上无人值守运行。功能覆盖多收件箱批量接入与预热毕业、DNS/SPF/DMARC 与退信防护、买家意图线索发现（购买信号、招聘信号、地图与社交抓取）、多轮自主跟进直至会议请求或资金话题触发人工接管。配置 10 家 LLM API 供应商与本地 Ollama 实现 7-LLM 故障切换，提供 Web 控制台、CRM 看板、Stripe 自激活页与 Telegram 入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多收件箱接入（Gmail/Outlook/Zoho/PrivateEmail）并支持 20+ 账户线性扩容
- DNS MX/SPF/DMARC 检查、退信率 HealthGate 与 24h–72h 隔离恢复
- 多供应商 LLM 故障切换，含 Groq/OpenRouter/Anthropic 与本地 Ollama
- 买家意图发现链：招聘信号、社交动态、Google Maps、OSM、可选 Apollo API

## 适用场景

- 自托管管理多域名冷邮件开发信与预热
- 自动化 B2B 线索发现与多轮跟进
- 监控退信率与收件箱健康度以保护发件域名信誉

## 场景标签

 · 领域:销售自动化/邮件外联

## 证据(README 行号)

> L10: **Self-hosted autonomous GTM, buyer-intent discovery, deliverability defense, and AI reply-closing infrastructure.*
> L12: OutboundOS is a production outbound revenue engine built with Python (`FastAPI`, `asyncio`, `httpx`, `dnspython`, `
> L85: 1. Open `http://localhost:8000/chat` and save one or more LLM API keys (**Groq**, **Gemini**, **NVIDIA NIM**, **Cer

## 星数曲线

```mermaid
xychart-beta
    title "ansh1325/OutboundOS 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b3dca2d0b474` · [字段定义](../../DATASET.md)*
