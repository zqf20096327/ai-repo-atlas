# Kevinlearynet/agentic-wp

⭐ 46 · PHP · 推送 2026-12-02 · [GitHub](https://github.com/Kevinlearynet/agentic-wp) · [官网](https://www.kevinleary.net) · 个人维护

**为 AI 编码 CLI 优化的极简 WordPress 定制主题**

一个裸骨架 WordPress 主题，通过移除模板引擎、构建管线与依赖安装等易使 AI 编码工具出错的环节，改用统一模式：AGENTS.md 作为唯一指令源（CLAUDE.md/GEMINI.md 一行导入）、任务配方、bin/check 一键校验、纯 PHP 视图与可预测目录结构。整个主题约 5,000 行，无 composer/npm 依赖，需配合 Advanced Custom Fields Pro 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 单一指令源，Claude Code、Codex、Gemini CLI 共读同一指南
- bin/check 一键 lint PHP 与编译检查 SCSS，附 HTTP 冒烟测试
- 无模板引擎、无 composer/npm 依赖、无构建转译步骤
- ACF 字段组以 JSON 形式纳入 git，可直接读写内容模型

## 适用场景

- 用 Claude Code/Codex 等 AI CLI 对 WordPress 站点做定制开发
- 作为低复杂度主题起点减少 AI 编码出错的代码库
- 团队以统一模式维护 ACF 字段组与模板结构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A bare bones, minimal custom WordPress theme with strong basic patterns that AI coding CLIs like Claude Code can wor
> L9: AI coding agents do their best work in codebases that are small, predictable, and explicit. Agentic WP removes the t
> L83: 4. Open the theme folder in your AI coding CLI of choice and start asking for changes.

## 星数曲线

```mermaid
xychart-beta
    title "Kevinlearynet/agentic-wp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-12-04 45 → 2026-12-12 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `694dde1749b2` · [字段定义](../../DATASET.md)*
