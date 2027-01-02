# asaptf/swift-extract

⭐ 35 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/asaptf/swift-extract) · 个人维护

**给 iOS/macOS 开发者的 Swift 结构化抽取库，从文档/图片提取类型化数据**

Swift 库：用 @Extractable 宏声明类型，从 PDF、照片（Vision OCR）、截图或纯文本中抽取经校验的类型化实例，通过 AnyLanguageModel 接入 Apple Intelligence、MLX、Core ML、llama.cpp 本地模型或 OpenAI/Anthropic/Gemini 云端模型。支持嵌套结构、流式输出、分块合并、语义不变量校验、字段证据信号与坐标溯源。要求 Swift 6.1+、iOS 17+/macOS 14+。README 声明非 KYC/身份验证产品，无生物识别与伪造检测。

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

- 声明 Swift 类型即定义抽取 schema，编译期检查不支持的字段类型
- 四类后端：Apple Intelligence、MLX/Core ML/llama.cpp 本地、OpenAI/Anthropic/Gemini 云端，切换不改 schema
- 语义不变量校验失败自动回传模型重试，支持 strict/reportViolations 两种策略
- 字段级证据信号与页面坐标 bounding box 溯源；MRZ 校验位算术验证

## 适用场景

- 从收据/发票照片离线提取结构化账目数据
- 在设备端处理证件类敏感文档，数据不出设备
- 从 PDF 合同或邮件正文提取订单与地址信息

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Define a Swift type. Point the library at anything — a PDF, a receipt photo, an ID document, a screenshot, or plai
> L5: Powered by any LLM: Apple Intelligence on-device, MLX / Core ML / llama.cpp locally, or OpenAI / Anthropic / Gemini 
> L34: Macros give compile-time schemas (no `Mirror`). Vision and PDFKit are first-party. AnyLanguageModel unifies provide

## 星数曲线

```mermaid
xychart-beta
    title "asaptf/swift-extract 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-04 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `31b2e2961f23` · [字段定义](../../DATASET.md)*
