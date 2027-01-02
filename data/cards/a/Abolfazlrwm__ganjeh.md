# Abolfazlrwm/ganjeh

⭐ 7 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Abolfazlrwm/ganjeh) · [官网](https://abolfazlrwm.github.io/ganjeh) · 个人维护

**面向波斯语用户的 Telegram/Bale 第二大脑，可检索并引用作答**

通过 Telegram 与 Bale 机器人构建个人存档：转发文本、链接、语音、PDF、银行短信后自动保存、打标签、提取正文、转录语音（Sokhan 或 Whisper 兼容服务）、按 Jalali 历记录账与提醒。检索基于 BM25 + 波斯语归一化（ی/ک、ZWNJ、数字）加 multilingual-e5-small 嵌入的混合搜索（RRF），默认无 LLM，用抽取式摘要与引用式 /ask；可接入 Ollama 或 OpenAI 兼容 API 生成带引用的答案。数据按用户 AES-256-GCM 加密，支持 Telegram Saved Messages 的 result.json 整体导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 波斯语归一化 + BM25/e5 混合搜索（RRF），基准 336 查询 Recall@5 0.938
- 每用户 AES-256-GCM 静态加密，密钥哈希盲索引仍可搜索
- 默认无 LLM 运行：抽取式摘要与带引用的 /ask
- 支持 Telegram 与 Bale 双平台及 Saved Messages 历史导入

## 适用场景

- 在 Telegram/Bale 里保存笔记并日后用波斯语搜索
- 对自己的存档提问并获得带出处的回答
- 转发伊朗银行短信自动记账并按 Jalali 月份汇总
- 自托管服务器上管理语音与 PDF 资料

## 场景标签

`知识库管理` `RAG` `语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask your own archive questions and get answers that cite their sources.
> L104:  `/ask` that returns cited passages. Plug in Ollama or any OpenAI-compatible API to get

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/ganjeh 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-10 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `be24e387cc44` · [字段定义](../../DATASET.md)*
