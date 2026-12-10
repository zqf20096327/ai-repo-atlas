# s-nagaev/chibi

⭐ 56 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/s-nagaev/chibi) · [官网](https://chibi.bot) · 个人维护

**自托管 Telegram AI 伴侣机器人，编排多家 AI 提供商完成任务**

Chibi 是一个自托管的异步 Telegram 机器人，将多个 AI 提供商、工具与子代理编排起来交付结果：代码修改、研究综合、媒体生成与运营任务。核心机制包括递归子代理委派、后台异步执行、文件系统与终端访问、持久记忆与上下文摘要、内置技能系统（可用 .md 文件扩展），并支持通过 MCP 接入 GitHub、浏览器、数据库等外部工具。需配置各提供商 API key，支持用户白名单与工具安全限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨提供商编排：可在会话中途切换模型，按任务路由
- 递归子代理与后台异步任务执行
- 内置技能系统：安装包自带技能，可通过 skills_dir 中 .md 文件自定义
- 通过 MCP 接入 GitHub、浏览器、Docker、数据库等外部工具

## 适用场景

- 在 Telegram 里让 AI 跑测试、分析失败并给出修复方案
- 派多个子代理并行做调研，30 分钟后交付综合报告
- 生成图像、视频与配乐并一起交付
- 通过 MCP 让 AI 审查 PR 并更新文档

## 场景标签

`聊天机器人` `AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L27: **Chibi** is an asynchronous, self-hosted **Telegram-based digital companion** that orchestrates multiple AI provid
> L39: Chibi supports multiple providers behind a single conversation. Add one key or many - Chibi can route per task.
> L233: ### 🔌 Extensible via MCP (Model Context Protocol)

## 星数曲线

```mermaid
xychart-beta
    title "s-nagaev/chibi 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-20", "2026-12-02", "2026-12-10"]
    y-axis "stars" 53 --> 58
    line [54, 56, 57, 56, 56]
```

2026-11-11 54 → 2026-12-10 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `60fa56595012` · [字段定义](../../DATASET.md)*
