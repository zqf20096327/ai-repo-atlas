# zhinjs/zhin

⭐ 136 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zhinjs/zhin) · [官网](http://zhin.js.org/) · 组织维护 · 中文 README

**TypeScript 聊天机器人框架：一套代码接入 20+ 平台**

面向聊天平台的 TypeScript bot 框架：一套代码库通过适配器接入 QQ、微信、Discord、Telegram、Slack 等 20+ 平台，适配器将各平台转换为统一消息模型。命令、中间件、组件、定时任务按文件自动注册；JSX 卡片在不支持按钮的平台降级为数字选项。IM 核心 <10MB 且不依赖 LLM，AI Agent（工具、三层 Markdown 记忆、MCP）为可选层，由向导命令启用；配套浏览器 Console 管理账号、权限、日志与紧急停止。要求 Node.js ≥22.19.0 与 pnpm 9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套代码库通过适配器同时接入 20+ 聊天平台
- 文件即功能：commands/tools 等目录放文件自动注册
- 生成隔离热重载：新代码启动失败时旧版本继续服务
- 可选 AI Agent 层：defineAgentTool 工具带权限与人工审批策略，支持 MCP

## 适用场景

- 为 QQ/Discord/Telegram 等多平台部署同一个社区机器人
- 在群里给 AI 助手添加带权限控制的自定义工具
- 通过浏览器 Console 无代码管理已部署机器人的账号与权限

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L70: Zhin.js is a TypeScript framework for **bots that live in chat apps** — community bots, personal assistants, notifi
> L75: - **Small by default (<10MB), AI when you want it.** The IM core needs no LLM dependencies. Add AI agents, tools, 3
> L130: |**AI Agent** *(optional)*|Answers messages no command matched and calls your tools|`tools/<name>/index.ts`, enabl

## 星数曲线

```mermaid
xychart-beta
    title "zhinjs/zhin 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-21"]
    y-axis "stars" 134 --> 138
    line [137, 136, 135, 136, 136]
```

2026-11-22 137 → 2026-12-21 136（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d86844e3a992` · [字段定义](../../DATASET.md)*
