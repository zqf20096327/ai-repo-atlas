# nishchaljs/MobiRAG

⭐ 30 · C++ · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nishchaljs/MobiRAG) · 个人维护

**Android 离线 RAG 应用：在手机上与本地 PDF 对话**

面向 Android 的隐私优先离线应用，用户可对手机存储中的 PDF 进行问答与摘要，全程无网络与遥测。机制：PDFBox 解析 PDF 并分块，ONNX 运行 all-MiniLM-L6-v2 生成句向量，FAISS 乘积量化压缩存储，检索阶段混合向量相似度与 TF-IDF 关键词匹配，取回文本后交由 llama.cpp 运行的本地 SLM（Qwen 0.5B）生成回答。仅存储元数据不存块文本，删除 PDF 后内容不可查询。需自行提供 ONNX 嵌入模型与 GGUF 模型文件，源码经 Android Studio 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 端侧运行：嵌入、向量检索与 SLM 推理均在手机本地完成
- FAISS 乘积量化将 384 维向量压缩至 48 字节（32 倍压缩）
- 混合检索：FAISS 向量相似度结合 TF-IDF 关键词重叠
- 仅存元数据不存块文本，删除 PDF 后内容即不可访问

## 适用场景

- 在无网络环境下查阅和检索手机里的论文与法律文档
- 对包含敏感内容的本地 PDF 进行隐私问答
- 在手机上对电子书内容提问和生成摘要

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **MobiRAG** (Mobile Retrieval-Augmented Generation) is a lightweight, privacy-first Android app that enables users t
> L21: |💬 SLM Chat with Context|On-device Small LM like Qwen 0.5B generates answers grounded in PDF context.|
> L41: - Combined context is used to prompt a local SLM (Qwen) to generate the answer

## 星数曲线

```mermaid
xychart-beta
    title "nishchaljs/MobiRAG 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-03 30 → 2026-12-08 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0ed4a414ad50` · [字段定义](../../DATASET.md)*
