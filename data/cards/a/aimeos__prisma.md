# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**PHP 多媒体/文本 LLM 统一接口库，接入 40+ 供应商**

轻量级 PHP 包，通过统一接口将多媒体与文本类大模型接入 PHP 应用。覆盖音频、图像、文本、视频四类 API：文本支持流式、结构化输出、翻译、嵌入、工具调用与 thinking budget；图像/音频/视频提供生成、编辑、转写、去噪、抠图等操作。支持异步任务轮询与取消、重试与响应大小限制等 HTTP 客户端配置。安装仅一条 composer 命令；OpenAI 兼容网关为 beta，且需手动指定 model 名称。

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

- 音频/图像/文本/视频四类统一 API，共 50+ 操作方法
- 官方接入 47 个供应商，含各功能的逐项支持矩阵
- 支持工具调用、人工审批、并发执行与异步任务轮询/取消
- 支持 OpenAI/Anthropic 兼容网关的自定义 url 指向

## 适用场景

- 在 PHP 应用中统一调用多家 LLM 供应商生成文本与结构化输出
- 为应用添加图像生成、OCR、音频转写、视频生成等多媒体 AI 能力
- 通过工具调用与异步任务队列构建 agent 流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L109: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-31"]
    y-axis "stars" 249 --> 254
    line [250, 251, 252, 253, 253]
```

2026-12-02 250 → 2026-12-31 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `698b67a164bb` · [字段定义](../../DATASET.md)*
