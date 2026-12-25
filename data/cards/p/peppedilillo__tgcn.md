# peppedilillo/tgcn

⭐ 3 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/peppedilillo/tgcn) · [官网](tgcn.eu) · 个人维护

**用 LLM 把 NASA GCN 天文通报解析为结构化数据的 Python 包**

面向天文学研究者的解析包：读取 NASA GCN Circulars（如伽马暴观测通报）文本，借助 LLM 提取其中的观测声明与物理量，生成类型化的 TypedCircular 结构化数据。支持从网页读取通报，提供 PyPI 安装与 uv 集成方式，需要 Python 3.13+ 与 OpenRouter API key，调用模型会产生费用；作者另运营 REST/SSE API 实时分发解析结果，可免去用户自行调用模型的成本。支持通过 DOI 引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 GCN 通报文本解析为 TypedCircular 类型化结构（含 claims/Quantity）
- 支持从网页读取通报并输出 JSON
- 提供官方 REST/SSE API 实时分发解析结果，可避免自行调用模型的开销

## 适用场景

- 把伽马暴等天文事件的通报文本转成可计算的结构化数据
- 通过 REST/SSE API 实时获取已解析的 GCN 通报数据
- 在天文研究流程中批量处理 GCN Circulars

## 场景标签

`文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L9: This is a package for
> L10: parsing NASA GCN Circulars into
> L11: structured data with LLMs.

## 星数曲线

```mermaid
xychart-beta
    title "peppedilillo/tgcn 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `83a8126fafce` · [字段定义](../../DATASET.md)*
