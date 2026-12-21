# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2026-12-20 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**给 PHP 开发者的多媒体 LLM 统一接口库**

轻量级 PHP 包，通过统一接口接入音频、图像、文本、视频相关的 LLM 服务。覆盖 40 余个 provider，按媒体类型提供方法：音频（转写、合成语音、降噪、分离音轨等）、图像（生成、抠图、OCR、放大、向量化等）、文本（生成、流式、结构化输出、翻译、嵌入）、视频（生成、续写、重绘、放大）。支持工具调用、schema 构建、异步作业轮询、OpenAI 兼容网关与自定义 provider，通过 Composer 安装。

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

- 音频/图像/文本/视频四类统一 API，40+ provider
- 工具调用与 schema 构建、工具调用人工审批
- 异步作业：轮询、队列、取消与恢复
- 支持 OpenAI/Anthropic 兼容网关与自定义 provider

## 适用场景

- 在 PHP 应用中统一调用多家图像/音频生成服务
- 为文本模型接入工具调用与结构化输出
- 通过 OpenAI 兼容网关接入本地推理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L106: ## Supported providers
> L154: Text generation also works with OpenAI-compatible services (beta) by passing their `url` to an existing provider, 

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-21"]
    y-axis "stars" 244 --> 254
    line [245, 248, 249, 250, 251, 252, 253, 253]
```

2026-11-22 245 → 2026-12-21 253（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5db9dc27472a` · [字段定义](../../DATASET.md)*
