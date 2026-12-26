# asaptf/swift-extract

⭐ 35 · Swift · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/asaptf/swift-extract) · 个人维护

**Swift 结构化抽取库：从 PDF/照片/文本提取类型化数据**

Swift 库，开发者声明 @Extractable 类型后，可从 PDF、照片截图（Vision OCR）或纯文本中经 LLM 生成经过校验的类型化实例。通过 AnyLanguageModel 统一接入 Apple Intelligence、MLX、Core ML、llama.cpp 本地模型及 OpenAI/Anthropic/Gemini 云端模型。提供编译期 schema 宏、语义不变量校验与重试、字段级 grounding 信号与 PDF/OCR 页码及包围盒溯源、长文档分块合并与流式输出。经 SPM 分发，另附 CLI 与 ReceiptScanner 示例工程；要求 Swift 6.1+、iOS 17+/macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明 Swift 类型即定义抽取 schema，编译期校验不支持的属性类型
- 不变量校验失败将具体错误回传模型重试，支持 strict/reportViolations 策略
- 字段级 grounding 信号与页码/归一化包围盒溯源，MRZ 校验位确定性解析
- MLX/CoreML/llama.cpp 重后端以可选 package traits 启用

## 适用场景

- 在 iOS/macOS 应用内离线抽取发票、收据、证件字段
- 对护照等敏感文档用端侧模型处理以避免数据出设备
- 对长合同/账单分块抽取并自动合并结果
- 为审核界面提供字段在原文中的高亮坐标

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Define a Swift type. Point the library at anything — a PDF, a receipt photo, an ID document, a screenshot, or plai
> L34: Macros give compile-time schemas (no `Mirror`). Vision and PDFKit are first-party. AnyLanguageModel unifies provide

## 星数曲线

```mermaid
xychart-beta
    title "asaptf/swift-extract 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-27 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f53d87208d12` · [字段定义](../../DATASET.md)*
