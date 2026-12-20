# Skull-boy/Finley

⭐ 24 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Skull-boy/Finley) · 个人维护

**Telegram 上的 AI 金融分析师：实时行情问答与研究提醒**

以 Telegram bot 形式运行的 AI 金融助手，基于 FastAPI 构建，接入 Gemini 模型与 Finnhub、yfinance、SEC EDGAR 数据源，提供实时报价、基本面、财报日历、SEC 文件检索、语音转写、PDF 分析与图表识别。核心机制包括 Qdrant+MongoDB 的混合语义记忆（BM25 稀疏+稠密向量 RRF 融合）、多 Gemini key 轮转网关以倍增免费额度、主动式价格提醒与晨报。依赖多个免费额度 API key；测试离线可跑（130 个 mock 用例）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Key Gemini 网关：429 冷却 65 秒自动轮转，3 个账号 3 倍免费额度
- 混合语义记忆：稀疏+稠密向量 RRF 融合，结构化 payload 可过滤字段
- 多模态输入：语音消息转写、PDF 分析、财务图表模式识别
- 启动预检：集成损坏时拒绝启动并指出具体配置项

## 适用场景

- 在 Telegram 里用自然语言查股票行情与基本面
- 自动跟踪自选股价格并按用户时区收晨报
- 发语音或丢 PDF 让 AI 分析财报内容
- 检索公司 SEC 文件（10-K/10-Q/8-K）与内部交易

## 场景标签

`AI 助手` `金融量化` · 领域:对话与助手

## 证据(README 行号)

> L5: Finley is a Telegram-native AI assistant that pairs Gemini with real-time data from Finnhub, yfinance, and SEC EDGAR
> L7: Runs on a 100% free-tier stack: Gemini with multi-key rotation, MongoDB + Qdrant (local Docker or cloud), no paid AP
> L81: ### Why Finley beats generic LLM wrappers:

## 星数曲线

```mermaid
xychart-beta
    title "Skull-boy/Finley 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-21 24 → 2026-12-20 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b7c58a40dbe7` · [字段定义](../../DATASET.md)*
