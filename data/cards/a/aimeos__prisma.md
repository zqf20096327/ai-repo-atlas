# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2026-12-19 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**PHP 多媒体 LLM 统一接入包，供应用开发者调用**

轻量级 PHP 包，通过统一接口将音频、图像、文本、视频相关的大语言模型接入 PHP 应用。按媒体类型划分 API 面：音频提供转写、配音、降噪、作曲等 10 个方法，图像提供生成、抠图、OCR、放大、向量化等 15 个方法，文本提供流式输出、结构化输出、翻译、嵌入等 6 个方法，视频提供生成、扩帧、超分等 8 个方法；统一提供工具调用、异步任务轮询、限流信息与按 HTTP 状态分类的异常。通过 Composer 安装，依赖 Guzzle HTTP 客户端发起请求，所有模型调用经由各 provider 的云端 API 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口覆盖音频/图像/文本/视频四类 API（转写、生成、OCR、向量化等）
- 接入 40+ 云端 provider，并支持 OpenAI/Anthropic 兼容网关自定义 url
- 提供流式输出、工具调用（含人工审批）、异步任务轮询与限流信息
- 流式 Schema builder 定义工具参数，支持从 JSON Schema 数组创建

## 适用场景

- 在 PHP 应用中统一调用多家厂商的语音转写与文本转语音
- 为 CMS 或电商系统添加图像生成、抠图与 OCR 能力
- 通过统一接口在多个文本模型供应商间切换而不改业务代码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L106: ## Supported providers
> L283: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-20"]
    y-axis "stars" 244 --> 254
    line [245, 248, 249, 250, 251, 252, 253, 253]
```

2026-11-21 245 → 2026-12-20 253（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d410ed4ad31b` · [字段定义](../../DATASET.md)*
