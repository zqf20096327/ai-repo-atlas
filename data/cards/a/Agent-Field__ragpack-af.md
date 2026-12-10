# Agent-Field/ragpack-af

⭐ 10 · Python · Apache-2.0 · 推送 2026-06-23 · [GitHub](https://github.com/Agent-Field/ragpack-af) · [官网](https://agentfield.ai/) · 组织维护

**从杂乱文档构建带引用的证据图谱与可查询 RAG 数据包**

基于 AgentField 与 baidu/Unlimited-OCR 的证据图谱系统：读取 PDF、扫描件、财报、邮件与日志，抽取实体、声明、指标和事件，按支持、矛盾、因果、时间四种关系连边；回答只从检索到的数据包片段生成并附引用，每个节点携带 sha256 与来源工件 ID。多 reasoner 流水线中打分、去重与图组装在代码中确定性地完成，最终图由代码而非 LLM 写出。通过 af CLI 或 REST API 调用，Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- typed 证据关系（support/contradiction/causality/temporal）显式成边
- 每条回答携带 chunk/artifact ID、置信度与未找到内容声明
- OCR_BACKEND=text 默认无需 GPU；SGLang sidecar 可启用 baidu/Unlimited-OCR 解析视觉工件
- 答案仅从检索片段生成，不做静默补全

## 适用场景

- 对财报、招股书等多文档做交叉证据比对与矛盾发现
- 需要每条结论可溯源到原文片段的问答检索
- 把扫描件、截图等视觉文档纳入知识图谱流水线

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L18: Naive RAG chunks text and hopes similarity search finds the right piece. Ragpack AF builds an **evidence graph firs
> L81: Every answer carries the chunk and artifact ids it used, a confidence, and what it could **not** find. No silent ga

## 星数曲线

```mermaid
xychart-beta
    title "Agent-Field/ragpack-af 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7de5eb457526` · [字段定义](../../DATASET.md)*
