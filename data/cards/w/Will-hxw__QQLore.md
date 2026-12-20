# Will-hxw/QQLore

⭐ 22 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Will-hxw/QQLore) · [官网](https://github.com/Will-hxw/QQLore/tree/main/docs) · 个人维护 · 中文 README

**把 QQ 群聊蒸馏为可追溯知识的检索与简报引擎**

面向即时通讯（QQNT 本地数据库）的知识合成引擎：离线三层知识管线把消息归一化（OCR/Vision、ASR）、切成不可变事件会话并蒸馏为带版本的 Topic 知识单元；在线侧提供四阶段混合检索（BM25 + BGE-M3 稠密/稀疏召回、RRF 融合、重排序）与 LangGraph 纠正式推理循环，输出带 [Topic N] 引用的回答。支持语义搜索、Multi-Query RAG 问答与自主 Agent 三种访问模式，附 React SPA、定时情报简报与 docker-compose 部署。数据源仅支持 Windows x86_64 与 macOS Apple Silicon 的 QQNT 本地客户端，其他环境可跳过 data-provider 运行其余栈。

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

- 三层 Message→Event→Topic 知识结构，带版本与完整数据溯源
- 四阶段混合检索：BM25 + BGE-M3 并行召回、RRF 融合、重排序
- LangGraph 纠正式推理：证据不足时改写查询并迭代检索
- 半日/周/月情报简报，确定性 [Topic N]→topicId 引用映射

## 适用场景

- 检索与追问散落在多个 QQ 群、跨数周的话题讨论
- 把碎片化群聊蒸馏成带版本、可引用的主题知识库
- 定期生成有事实依据的群聊情报简报
- 在本地 WebUI 中做带引用的多路 RAG 问答

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  QQLore is an agentic retrieval and knowledge synthesis engine for instant messaging.
> L36: QQLore solves this with a dual-plane design: an **offline three-tier knowledge distillation pipeline** (`Message ->
> L69: |`ai-model`|`7979`|Multimodal enrichment (OCR/Vision, ASR), structured topic distillation, BGE-M3 embedding & index

## 星数曲线

```mermaid
xychart-beta
    title "Will-hxw/QQLore 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-21 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `fdbed8ee7902` · [字段定义](../../DATASET.md)*
