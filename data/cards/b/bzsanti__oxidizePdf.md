# bzsanti/oxidizePdf

⭐ 200 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bzsanti/oxidizePdf) · [官网](https://bzsanti.github.io/oxidizePdf/) · 个人维护

**纯 Rust 实现的 PDF 工具库，为 AI/RAG 提供结构感知分块**

以单个 Rust crate 提供 PDF 全流程处理：生成、解析（PDF 1.0-1.7）、加解密、数字签名验证、PDF/A 校验、JBIG2 解码、发票信息抽取（ES/EN/DE/IT）与页面拆分合并。面向 AI/RAG 场景提供结构感知分块，每个 chunk 携带页码、边界框、元素类型、标题上下文与 token 估算，可导出 Markdown/JSON 供向量库摄取；分块前缀上下文为确定性计算，不调用 LLM。通过 Cargo 安装，另提供 CLI crate。页面栅格化不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rag_chunks 输出含页码、边界框、元素类型、标题上下文与 token 估算的元数据块
- 无 ML 的确定性上下文前缀（Contextual Retrieval 的 no-ML 类似实现）
- PDF 解析 99.3% 成功率（9,000+ 真实 PDF 测试语料）与损坏恢复解析
- 纯 Rust 实现，无 C 绑定与原生加密库依赖

## 适用场景

- 构建 PDF 摄取的 RAG 管道并输出向量库可用的结构化分块
- 解析、拆分、合并、加解密与验证 PDF/A 文档
- 从欧洲多语言发票中抽取结构化数据
- 无需 C 依赖的纯 Rust PDF 处理部署

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: **A comprehensive PDF toolkit written in pure Rust.** Generate, parse, modify,
> L23: |Build an AI/RAG ingestion pipeline|`rag_chunks`|
> L54: Most PDF libraries give you a wall of text. oxidize-pdf gives you **structured, metadata-rich chunks** ready for yo

## 星数曲线

```mermaid
xychart-beta
    title "bzsanti/oxidizePdf 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 193 --> 201
    line [194, 195, 198, 199, 200, 199, 199]
```

2026-11-20 194 → 2026-12-19 199（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49d472a9926a` · [字段定义](../../DATASET.md)*
