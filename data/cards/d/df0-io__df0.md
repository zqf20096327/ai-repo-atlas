# df0-io/df0

⭐ 119 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/df0-io/df0) · [官网](https://df0.io) · 个人维护

**本地优先的 C++20 数据处理 SDK，供开发者构建可审计数据管道**

以 C++20 编写的可嵌入 SDK，不是独立服务或解析器：开发者将其编译进自己的应用，用 operator| 组合管道完成摄取、格式检测、解析、OCR、转换（过滤/翻译/分类/实体抽取/嵌入）与导出。默认本地运行，AI 步骤（llama.cpp 本地推理、可选 OpenAI/云 AI）以显式管道步骤集成，不隐式上传数据；DICOM 解析需另购商业库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 100+ 格式解析：PDF、Office 新旧格式、EML/PST、iWork、DICOM（商业库）、归档等
- 图像 OCR 支持 100+ 种语言且支持单图多语言
- 可选 llama.cpp 集成与本地 IBM Granite 4.0 1B 模型（CPU 推理）
- 依赖注入审计器与 strict/relaxed 安全策略，强调确定性执行

## 适用场景

- 将 PDF、邮件归档等脏数据规范化为可用于 RAG/嵌入的文档元素
- 在受监管的本地环境中构建可审计的数据处理管道
- 对不可信/畸形输入做格式检测与结构化解析而不崩溃宿主进程

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: DF-0 is an embeddable software development kit (SDK): a set of reusable C++ building blocks for building data-proces
> L128: - **Llama.cpp Integration** (optional `local-ai-llama` feature): The SDK integrates seamlessly with llama.cpp, all

## 星数曲线

```mermaid
xychart-beta
    title "df0-io/df0 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-25", "2026-12-17"]
    y-axis "stars" 118 --> 121
    line [119, 120, 119, 119]
```

2026-11-18 119 → 2026-12-17 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47c25d2ae594` · [字段定义](../../DATASET.md)*
