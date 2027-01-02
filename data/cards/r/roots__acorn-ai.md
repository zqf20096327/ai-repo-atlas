# roots/acorn-ai

⭐ 29 · PHP · MIT · 推送 2026-12-31 · [GitHub](https://github.com/roots/acorn-ai) · [官网](https://roots.io/announcing-acorn-ai/) · 组织维护

**在 WordPress 中使用 laravel/ai 并接入 Abilities API 的 Acorn 包**

Acorn 包，封装 laravel/ai 并将其接入 WordPress Abilities API：通过 Acorn 服务容器在 WordPress 内提供 agents、tools、embeddings、图像生成、音频、转录与 reranking 等能力；用 wp acorn 脚手架命令生成 agent/tool/ability 类，ability 经 Laravel 容器解析获得依赖注入，可通过 REST API 与 WordPress MCP Adapter 暴露给 AI agent 调用，支持按类别组织与权限控制。要求 PHP 8.4+、WordPress 6.9+、Acorn 5.0+，通过 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 laravel/ai 并在 WordPress 内通过 Acorn 容器提供完整功能集
- wp acorn make:agent / make:tool / make:ability 脚手架命令
- ability 经 REST API（wp-abilities/v1）与 WordPress MCP Adapter 暴露给 AI agent
- laravel/ai 的 API key 自动以环境变量传递给 WordPress AI provider 插件，不落 wp_options

## 适用场景

- 在 WordPress 站点内构建可被 Claude/Cursor 等 agent 调用的 AI 能力（MCP 工具）
- 用 laravel/ai 的 agent 与工具体系开发 WordPress AI 功能
- 为 WordPress 文章等资源添加 AI 摘要等 REST 接口

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI support for Acorn — wraps laravel/ai and adds first-class integration with the WordPress Abilities API.
> L50: `roots/acorn-ai` includes laravel/ai and makes it available inside WordPress via Acorn's container. You get the ful
> L68: The WordPress Abilities API (WordPress 6.9+) provides a standardized way to define capabilities that AI agents can 

## 星数曲线

```mermaid
xychart-beta
    title "roots/acorn-ai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-04 26 → 2027-01-02 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3016ac0e89d2` · [字段定义](../../DATASET.md)*
