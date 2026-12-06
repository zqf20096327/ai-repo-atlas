# anthropics/anthropic-sdk-php

⭐ 203 · PHP · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/anthropics/anthropic-sdk-php) · 组织维护

**PHP 开发者接入 Claude API 的官方 SDK**

Anthropic 官方 PHP SDK，封装 Claude API 供 PHP 应用调用。通过 Composer 安装，依赖 PSR-18 HTTP 客户端（如 Guzzle），要求 PHP 8.1.0+。README 提供快速上手示例（创建 Client 并调用 API），完整文档托管在 platform.claude.com。许可为 Apache 2.0，早期版本及先前合并的第三方贡献保留 MIT 许可。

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

- Composer 一行安装（anthropic-ai/sdk:^1.17.0）
- 基于 PSR-18 HTTP 客户端抽象，可搭配 Guzzle
- 官方文档站点提供完整 API 参考
- Apache 2.0 与历史 MIT 双许可说明

## 适用场景

- 在 PHP Web 应用中调用 Claude 模型
- 为 Laravel/Symfony 项目集成 Anthropic API
- 服务端 PHP 脚本访问语言模型能力

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The Anthropic SDK for PHP provides access to the Claude API from PHP applications.
> L14: composer require "anthropic-ai/sdk:^1.17.0"

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-php 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 193 --> 204
    line [194, 198, 201, 202, 201, 202, 201, 200, 201, 203, 203]
```

2026-11-06 194 → 2026-12-06 203（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a99fe39b76c5` · [字段定义](../../DATASET.md)*
