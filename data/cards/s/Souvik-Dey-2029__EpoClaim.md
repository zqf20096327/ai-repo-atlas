# Souvik-Dey-2029/EpoClaim

⭐ 3 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Souvik-Dey-2029/EpoClaim) · [官网](https://epoclaim.onrender.com) · 个人维护

**为 AI 生成的回答做时效性与事实核查的验证引擎**

面向 AI 生成答案的核查系统：将复合断言拆解为原子命题（S-P-O 结构与字符区间），用 BM25 与稠密向量检索融合（RRF，k=60）获取中立立场证据，结合 Tavily 实时搜索，按指数半衰期模型给证据年龄打分，区分事件有效时间与文档发布时间（双时态推理），输出 SUPPORTED/CONTRADICTED/OUTDATED 等五类裁决及置信区间。提供 FastAPI 后端、React 前端、Chrome 扩展（实时核查 ChatGPT 与 Gemini 页面回答）、Python/TypeScript SDK 及 18 场景基准测试。未配置 API key 时默认离线确定性模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子命题拆解（S-P-O 结构、精确字符区间）
- BM25 + 稠密向量 RRF 融合检索与 Tavily 实时网络证据
- 指数半衰期证据衰减与双时态推理（历史不变量 vs 易变事实）
- Chrome MV3 扩展在 ChatGPT/Gemini 页面实时生成裁决卡片

## 适用场景

- 核查 ChatGPT/Gemini 回答是否已被新事实取代或推翻
- 为 AI 问答系统补充带溯源的时效性评估
- 基于检索到的权威引用生成修订后的答案

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: **EpoClaim** is a research-grade temporal freshness and factual verification engine for AI-generated answers. It di
> L50: - **Live AI Monitoring**: Automatically detects completed assistant responses via DOM completion observers, or trig

## 星数曲线

```mermaid
xychart-beta
    title "Souvik-Dey-2029/EpoClaim 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5ed28ef0e59` · [字段定义](../../DATASET.md)*
