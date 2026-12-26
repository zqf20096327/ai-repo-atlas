# Skull-boy/Finley

⭐ 24 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Skull-boy/Finley) · 个人维护

**Telegram 上的个人 AI 金融分析助手：实时行情与研究问答**

基于 FastAPI 与 python-telegram-bot 的 Telegram 机器人，将 Gemini 接入 Finnhub、yfinance、SEC EDGAR 数据源，提供实时行情、基本面、财报日历、SEC 文件查询、语音转写、PDF 分析与价格提醒、晨报。机制上采用多 Key 轮换网关扩容免费配额，Qdrant 混合检索（BM25 稀疏 + 稠密向量 RRF 融合）做语义记忆，MongoDB 存储历史与降级回退。需自备多项免费 API key，本地以 Docker 运行 MongoDB 与 Qdrant。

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

- Gemini 多 Key 轮换网关：429 冷却 65 秒自动切换，扩容免费配额
- Qdrant 混合检索语义记忆（BM25 稀疏 + 稠密向量 RRF 融合，结构化过滤字段）
- 语音消息转写、PDF 分析、图表图像模式识别等Gemini 多模态能力
- 启动预检：集成损坏时拒绝启动并打印需修复的配置项

## 适用场景

- 在 Telegram 里用自然语言查询股票行情、基本面与 SEC 文件
- 设置自选股价格提醒并定时接收个性化晨报
- 发送语音或 PDF 让 AI 分析并记住个人偏好

## 场景标签

`AI 助手` `金融量化` · 领域:对话与助手

## 证据(README 行号)

> L5: Finley is a Telegram-native AI assistant that pairs Gemini with real-time data from Finnhub, yfinance, and SEC EDGAR
> L7: Runs on a 100% free-tier stack: Gemini with multi-key rotation, MongoDB + Qdrant (local Docker or cloud), no paid AP
> L116: ### Semantic Memory (hybrid retrieval)

## 星数曲线

```mermaid
xychart-beta
    title "Skull-boy/Finley 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc9b68706856` · [字段定义](../../DATASET.md)*
