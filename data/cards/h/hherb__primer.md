# hherb/primer

⭐ 14 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/hherb/primer) · [官网](https://primer-ai.org/) · 个人维护

**面向儿童的苏格拉底式 AI 学习伴侣，支持本地离线运行**

以提问引导代替直接告知的儿童学习伴侣：孩子提问时优先用引导性问题带其自行发现答案，纯事实问题先答后追问。关键机制包括混合检索（BM25+稠密向量，RRF 融合）驱动的知识库（内置英/德三套语料）、按 turn 记录的 SQLite 会话持久化、参与度分类器、概念抽取与理解深度分类器、Leitner 间隔重复词汇回顾及会话休息建议。可对接云端 API 或本地模型运行，数据默认留在设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Anthropic/DeepSeek/Ollama/OpenAI 兼容服务/in-process llama.cpp/Android Qualcomm NPU 多后端
- 混合检索：BM25+稠密向量经 RRF 融合，无嵌入器时回退 BM25
- 参与度分类器、概念抽取器与理解分类器逐 turn 持久化到 SQLite
- Leitner 间隔重复（1d/3d/7d/14d/30d）将旧概念被动织回对话

## 适用场景

- 让孩子通过语音/文字对话自行探索科学问题
- 无网络或偏好本地数据时离线运行学习伴侣
- 跨会话追踪孩子对各概念的理解深度与词汇记忆
- 德语环境用 Klexikon 语料进行儿童问答

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A Socratic AI learning companion for children — inspired by the Young Lady's Illustrated Primer in Neal Stephenson's
> L31: **Phase 0.1 done; Phase 0.2 done; Phase 0.3 done.** The trait architecture and module boundaries are in place, the 
> L44: - **Hybrid retrieval (BM25 + dense vector)** — the knowledge base and the long-term-memory layer both run a lexical

## 星数曲线

```mermaid
xychart-beta
    title "hherb/primer 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-04 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ec0746f61cd2` · [字段定义](../../DATASET.md)*
