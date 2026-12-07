# Surething-io/cockpit

⭐ 49 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Surething-io/cockpit) · [官网](https://opencockpit.dev) · 个人维护 · 中文 README

**面向开发者的开源 Claude Code GUI，支持多 LLM 引擎与多项目并行会话**

基于 Claude Agent SDK 构建的 web 客户端-服务器架构工作台：默认接入 Claude，可在标签页中并行打开 Codex、Grok Build、DeepSeek、GLM、Kimi 或本地 Ollama 会话。内置 xterm.js 终端、Chrome 浏览器控制、PostgreSQL/MySQL/Redis 查看面板、行级代码评论回传 AI、内置斜杠技能（/qa /spec /cr 等）、定时任务与持久化子代理（Bots）。API key 本地存储，无遥测，可自托管到共享开发机供团队使用。需 Node ≥ 22.19，无原生桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种引擎并排标签会话：Claude、Codex、Grok Build、DeepSeek、GLM、Kimi、Ollama
- Smart Bubbles：Chrome、PostgreSQL、MySQL、Redis 可由 agent 驱动
- CodeMap 与 CodeGraph：基于 tree-sitter 索引的调用图浏览与影响分析
- web 客户端-服务器架构，可自托管供团队多浏览器访问

## 适用场景

- 多个项目并行跑 AI 编码会话并统一管理
- 团队在共享开发机上自托管，各自通过浏览器接入
- 让 agent 直接操作浏览器与数据库完成开发闭环
- 用内置 /cr /spec 等技能规范 AI 编码流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: > **OpenCockpit is the open Claude Code GUI for any LLM** — an IDE-like workbench for the whole dev loop. Run multi
> L31: Cockpit is the instrument panel. It does **not** replace Claude Code; it stands on top of the official Agent SDK an

## 星数曲线

```mermaid
xychart-beta
    title "Surething-io/cockpit 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-26", "2026-12-07"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 48, 49, 49]
```

2026-11-07 44 → 2026-12-07 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b5398c1dd570` · [字段定义](../../DATASET.md)*
