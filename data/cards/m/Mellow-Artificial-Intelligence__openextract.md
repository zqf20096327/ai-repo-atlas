# Mellow-Artificial-Intelligence/openextract

⭐ 18 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Mellow-Artificial-Intelligence/openextract) · [官网](https://mellow-artificial-intelligence.github.io/openextract/) · 组织维护

**用 LLM 从文档/图像/音频/视频提取结构化数据的 Python 库**

Python 库与 Rust CLI：传入 Pydantic schema、模型字符串和文本/文件/URL/bytes 源，调用 extract 返回经 schema 校验的实例。仅依赖 HTTPX 与 Pydantic，所有 provider 通过 HTTP 调用，无需安装各家 SDK。支持字段约束校验并将校验失败反馈给模型重试一次；URL 下载上限 50 MiB；不支持流式输出；校验仅检查结构与类型而非事实。要求 Python 3.12+，Rust CLI 通过 cargo 从源码安装，crates.io 与预编译二进制在下一版本提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic schema 定义提取结构，字段描述/约束/校验器生效
- 校验失败作为反馈回传模型重试一次，随后抛出 SchemaValidationError
- 统一 provider:model 字符串接入十余家 HTTP API，仅依赖 HTTPX 与 Pydantic
- 同一提取逻辑提供 Python 库与 Rust CLI 两种形态

## 适用场景

- 从发票 PDF 提取供应商、总额、币种等字段
- 对音频/视频文件按 schema 生成结构化记录
- 通过 Mistral OCR 对扫描件做文档标注提取

## 场景标签

`文档解析` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: **Extract structured data from documents, images, audio, and video using LLMs.**
> L13: Pass a Pydantic schema, a model, and a source to `extract`. You get back a validated instance.

## 星数曲线

```mermaid
xychart-beta
    title "Mellow-Artificial-Intelligence/openextract 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-30 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3836adcc207c` · [字段定义](../../DATASET.md)*
