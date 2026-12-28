# kochetkov-ma/claude-brewcode

⭐ 43 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**为 Claude Code 提供技能/代理/审查插件的市场套件**

面向 Claude Code 的插件市场仓库，包含三个 mods（占位符指令、计划努力级别、定时提醒）与三个插件（brewcode 仓库准备、brewtools 日常工具、brewdoc 文档），提供语义代码搜索、约定文档、项目代理、审查命令、文件任务板、文本优化、密钥扫描、发布页面等 14 个技能与 6 个代理。通过 claude plugin 命令安装，要求 Claude Code 2.1.333+，macOS/Linux 运行，不支持原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `++r`/`++m` 等占位符以单条指令触发审查、管理等固定工作流
- 14 个技能与 6 个代理，含 skill/agent/mod 创建器
- semble-setup 提供经 Git 与团队共享的语义代码搜索（本机运行）
- /brewdoc:publish 无需账号将文件发布为网页链接

## 适用场景

- 为接入 Claude Code 的项目一键配置搜索、约定、代理与审查
- 合并前用 /superreview 做深度代码审查
- 用文件任务板管理多步骤开发任务

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L8: Add-ons for Claude Code, all from one marketplace:
> L126: |Claude Code 2.1.333 or newer|required by the mods; use a current version for the plugins too|
> L127: |macOS 13+|the tests also pass on Linux; native Windows is not supported|

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-18", "2026-12-28"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-29 40 → 2026-12-28 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dc4088ef2980` · [字段定义](../../DATASET.md)*
