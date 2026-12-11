# gatty582196695/gatty-agent

⭐ 3 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gatty582196695/gatty-agent) · [官网](https://api.gattycheng.cloud) · 个人维护 · 中文 README

**面向 AI agent 的香港金融/合规数据 API：SFC 名单、港股公告、微信抓取与 PDF OCR**

以 x402 按次付费（Base 链 USDC）形式提供 9 个端点：SFC 加密牌照与可疑 VATP 黑名单查询、HKEXnews 17,000+ 港股公告检索与 PDF 直链、HKMA/SFC/HKEX 监管聚合流、微信公众号反爬抓取、扫描件 PDF→Markdown OCR、双语事实核查与深度研究。响应附带 fetched_at_utc 与 SHA-256 溯源，失败请求（HTTP 422）不结算。接入方式含远程 MCP、npx 本地 MCP 桥、直接 HTTP 调用，并附 GitHub Actions 与 LangChain 工具模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个付费端点覆盖 SFC 合规、港股公告、微信抓取、扫描 PDF OCR、事实核查与深度研究
- x402 按次付费（Base USDC），HTTP 422 失败不结算，响应含 SHA-256 溯源
- 远程 MCP（零安装）与 npx 本地 MCP 桥两种接入方式
- 提供 GitHub Actions 定时任务与 LangChain/LangGraph/CrewAI 工具集成模板

## 适用场景

- 让 agent 查询香港 SFC 加密平台牌照与可疑黑名单状态
- 监控自选港股公告并自动 OCR 财报 PDF 推送到 Telegram/Slack
- 抓取微信公众号全文并对扫描监管文件做 OCR
- 对中英文金融信息做多来源事实核查

## 场景标签

`金融量化` `OCR` `文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L16: ## Why Autonomous Agents Call GattyAgent (High-Scarcity Primary Data)
> L22: |**Hong Kong SFC Crypto Compliance & Blacklist**|Scattered HTML tables across SFC VATP & 3,200+ Alert List entries|
> L44: |`POST /v1/extract`|**$0.03**|`4–15s` · 10m cache|WeChat + scanned Chinese/HK PDF Vision OCR → structured summary, 

## 星数曲线

```mermaid
xychart-beta
    title "gatty582196695/gatty-agent 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b25dc06c6cb9` · [字段定义](../../DATASET.md)*
