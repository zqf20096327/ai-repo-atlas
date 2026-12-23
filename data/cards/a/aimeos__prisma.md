# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**PHP 开发者：用统一接口接入多媒体与文本 LLM 服务商**

面向 PHP 应用的 LLM 接入库，提供统一接口调用音频、图像、文本、视频四类 API：音频含转写、配音、降噪、去混音等 10 个方法，图像含生成、修复、抠图、OCR、向量化等 16 个方法，文本含生成、流式、结构化输出、翻译、向量化，视频含生成、延长、重绘等 11 个方法。支持 40 多个服务商，支持工具调用、Schema 构建、异步任务轮询与取消，并兼容 OpenAI/Anthropic 协议网关。安装方式为 Composer 包。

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

- 统一接口覆盖音频/图像/文本/视频四类多媒体 LLM 能力
- 列出 40+ 支持的服务商及各方法支持矩阵
- 支持 OpenAI-compatible 与 Anthropic-compatible 网关的 url 覆写
- 提供工具调用、Schema builder、异步任务与限流信息等机制

## 适用场景

- 在 PHP 项目中生成或编辑图片和视频
- 接入多家服务商做语音转写与文本转语音
- 统一调用不同 LLM 做文本生成与结构化输出
- 按支持矩阵选择满足特定媒体功能的服务商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L109: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 244 --> 254
    line [245, 248, 249, 250, 251, 252, 253, 253]
```

2026-11-24 245 → 2026-12-23 253（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e8a28b30097b` · [字段定义](../../DATASET.md)*
