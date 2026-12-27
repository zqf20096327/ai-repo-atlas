# zhinjs/zhin

⭐ 136 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zhinjs/zhin) · [官网](http://zhin.js.org/) · 组织维护 · 中文 README

**TypeScript 机器人框架：一份代码跑 20+ 聊天平台，AI 可选**

面向聊天平台的 TypeScript 机器人框架：适配器把各平台统一为单一消息模型，命令/中间件/组件/定时任务按文件自动注册，支持跨平台 JSX 卡片与生成隔离热重载。核心包及依赖小于 10MB，默认不含 LLM 依赖；AI Agent、工具、记忆与 MCP 通过向导可选启用，工具调用前有权限与人工审批策略。提供浏览器 Console 管理账户、权限、日志与紧急停止。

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

- 一份代码库接入 20+ 平台（QQ/Discord/Telegram/Slack/微信等）
- 可选 AI Agent：defineAgentTool 工具 + 安全策略 + 三层 Markdown 记忆 + MCP
- 生成隔离热重载，新代码启动异常时旧版本继续服务
- 浏览器 Console 管理实例、权限、日志与终端

## 适用场景

- 一套代码同时运营多个聊天平台的社区/客服/通知机器人
- 给群聊机器人加受权限管控的 AI 助手与自定义工具
- 不写代码、通过浏览器 Console 管理已部署的机器人

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Write once in TypeScript. Run your bot across 20+ chat platforms.
> L74: - **Small by default, AI when you want it.** The `zhin.js` package with its dependencies is under 10MB and needs no
> L129: |**AI Agent** *(optional)*|Answers messages no command matched and calls your tools|`tools/<name>/index.ts`, enabl

## 星数曲线

```mermaid
xychart-beta
    title "zhinjs/zhin 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-27"]
    y-axis "stars" 134 --> 138
    line [137, 136, 135, 136, 136]
```

2026-11-28 137 → 2026-12-27 136（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e1ad009e1f19` · [字段定义](../../DATASET.md)*
