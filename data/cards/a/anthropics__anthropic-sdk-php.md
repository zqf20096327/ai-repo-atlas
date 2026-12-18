# anthropics/anthropic-sdk-php

⭐ 205 · PHP · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/anthropics/anthropic-sdk-php) · 组织维护

**PHP 开发者接入 Claude API 的官方 SDK**

官方 PHP SDK，封装 Anthropic API 的调用，使 PHP 应用可直接使用 Claude 模型。通过 Composer 安装，要求 PHP 8.1.0+ 与 PSR-18 HTTP 客户端（未安装时可用 Guzzle 补齐）。采用 Apache-2.0 许可，早前以 MIT 许可发布的版本仍按 MIT 条款保留，文档位于 platform.claude.com。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Composer 包形式分发，提供 PHP 对 Claude API 的访问
- 依赖 PSR-18 HTTP 客户端接口，缺省可配 Guzzle
- 同时包含 Apache-2.0 与历史版本的 MIT 许可条款

## 适用场景

- 在 PHP Web 应用中调用 Claude API
- 为 PHP 后端服务接入 Anthropic 模型能力

## 场景标签

 · 领域:LLM 接入/客户端库

## 证据(README 行号)

> L5: The Anthropic SDK for PHP provides access to the Claude API from PHP applications.
> L14: composer require "anthropic-ai/sdk:^1.22.0"

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-php 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-18"]
    y-axis "stars" 199 --> 205
    line [202, 201, 200, 201, 203, 204, 204]
```

2026-11-19 202 → 2026-12-18 204（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fb29219c2623` · [字段定义](../../DATASET.md)*
