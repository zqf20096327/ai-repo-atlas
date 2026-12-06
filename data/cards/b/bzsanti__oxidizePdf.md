# bzsanti/oxidizePdf

⭐ 199 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bzsanti/oxidizePdf) · [官网](https://bzsanti.github.io/oxidizePdf/) · 个人维护

**给 AI/RAG 流水线用的纯 Rust PDF 处理与结构化分块库**

纯 Rust 编写的 PDF 工具箱：支持 PDF 生成、解析、拆分合并旋转、加密读写、PKCS#7 签名验证与 PDF/A 校验（8 级），无 C 依赖。面向 AI/RAG 场景提供 rag_chunks 结构化分块：输出页码、包围盒、元素类型、标题上下文与 token 估计，可序列化为 JSON 供向量库摄入，并含确定性上下文前缀（无 LLM/GPU）与发票字段抽取（ES/EN/DE/IT）。限制：不做页面栅格化，不支持证书收件人加密，PAdES 不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rag_chunks 输出带页码、包围盒、元素类型与标题上下文的结构化分块
- 确定性 Contextual Retrieval 前缀，无 LLM/GPU、可复现
- PDF 解析/生成/加密/签名验证/PDF/A 校验集中于单一 Rust crate
- 6 种抽取 profile 与 LLM 优化的 Markdown/JSON 导出格式

## 适用场景

- 为 RAG 流水线把 PDF 切成带溯源页码的结构化分块
- 在无 C 依赖的环境中做 PDF 解析与文本抽取
- 验证 PDF/A 合规性并检查数字签名
- 从西/英/德/意发票 PDF 中抽取字段

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: **A comprehensive PDF toolkit written in pure Rust.** Generate, parse, modify,
> L15: workflows or continue into structure-aware chunks for AI/RAG applications.
> L23: |Build an AI/RAG ingestion pipeline|`rag_chunks`|

## 星数曲线

```mermaid
xychart-beta
    title "bzsanti/oxidizePdf 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 191 --> 200
    line [192, 194, 193, 194, 195, 198, 199, 199]
```

2026-11-06 192 → 2026-12-06 199（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d776820875ee` · [字段定义](../../DATASET.md)*
