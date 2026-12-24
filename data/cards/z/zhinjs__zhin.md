# zhinjs/zhin

⭐ 136 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zhinjs/zhin) · [官网](http://zhin.js.org/) · 组织维护 · 中文 README

**TypeScript 机器人框架：一套代码跑 20+ 聊天平台，可选 AI Agent**

面向聊天应用的 TypeScript 框架，通过适配器将 QQ、微信、Discord、Telegram、Slack 等 20+ 平台统一为单一消息模型，一套代码多平台运行。功能以文件为单位自动注册（commands/middlewares/tools 等目录），支持跨平台 JSX 卡片与生成隔离的热重载。核心 <10MB，无 LLM 依赖；通过 `npx zhin setup --ai` 可选启用 AI Agent、工具、三层 Markdown 记忆与 MCP，并带权限与人工审批安全策略。另提供浏览器 Console 做账号、权限、日志与应急停止管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套代码接入 20+ 聊天平台（统一消息模型的适配器体系）
- 文件即功能的自动注册与生成隔离热重载（新版本启动异常时旧版本继续服务）
- 可选 AI Agent：工具调用前有权限、可见性与人工审批策略，支持 MCP 外部工具
- 浏览器 Console 分四级对象管理功能开关、角色与聊天记录

## 适用场景

- 为一个机器人同时接入多个 IM 平台
- 写 TypeScript 插件扩展群机器人命令与工具
- 给群聊机器人加带审批的 AI 助手能力
- 不写代码，通过浏览器 Console 管理已部署机器人

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L70: Zhin.js is a TypeScript framework for **bots that live in chat apps** — community bots, personal assistants, notifi
> L75: - **Small by default (<10MB), AI when you want it.** The IM core needs no LLM dependencies. Add AI agents, tools, 3
> L130: |**AI Agent** *(optional)*|Answers messages no command matched and calls your tools|`tools/<name>/index.ts`, enabl

## 星数曲线

```mermaid
xychart-beta
    title "zhinjs/zhin 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 134 --> 138
    line [137, 136, 135, 136, 136]
```

2026-11-25 137 → 2026-12-24 136（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `969b03ad5c71` · [字段定义](../../DATASET.md)*
