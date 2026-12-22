# zhinjs/zhin

⭐ 136 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zhinjs/zhin) · [官网](http://zhin.js.org/) · 组织维护 · 中文 README

**TypeScript 聊天机器人框架：一套代码跑 20+ 平台，AI 可选**

面向聊天平台的 TypeScript 机器人框架：适配器将 20+ 平台（QQ、Discord、Telegram、Slack、微信、钉钉、飞书等）转换为统一消息模型，一份代码同时运行多账号。功能以文件为单位注册（commands/middlewares/tools 等目录），支持代际隔离热重载与跨平台 JSX 卡片降级。IM 核心 <10MB 且不依赖 LLM，AI Agent（工具、三层 Markdown 记忆、MCP）可经 setup 向导按需启用，并带浏览器 Console 做多级权限运维。要求 Node.js ≥22.19。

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

- 一套代码经适配器运行 20+ 聊天平台，多账号并行
- 文件即功能：commands/tools/schedules 等目录自动注册
- 生成隔离热重载：新代码启动失败时旧版本继续服务
- AI 可选启用：Agent 工具、MCP、权限与人工审批策略

## 适用场景

- 一套代码同时接入 QQ、Discord、Telegram 等多个聊天平台
- 为群聊机器人添加受权限管控的 AI 助手与自定义工具
- 通过浏览器 Console 管理机器人实例、权限与日志

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Write once in TypeScript. Run your bot across 20+ chat platforms.
> L75: - **Small by default (<10MB), AI when you want it.** The IM core needs no LLM dependencies. Add AI agents, tools, 3
> L121:                                                   └──▶ AI Agent (optional) ──▶ Tools

## 星数曲线

```mermaid
xychart-beta
    title "zhinjs/zhin 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-22"]
    y-axis "stars" 134 --> 138
    line [137, 136, 135, 136, 136]
```

2026-11-23 137 → 2026-12-22 136（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `78be1da501b6` · [字段定义](../../DATASET.md)*
