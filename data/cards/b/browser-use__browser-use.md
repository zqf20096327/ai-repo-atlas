# browser-use/browser-use

⭐ 124,202 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/browser-use/browser-use) · [官网](https://browser-use.com) · 组织维护

**AI agent 的隐身浏览器基础设施：任务驱动的开源浏览器代理**

面向 AI agent 的浏览器自动化基础设施：开源 Python/TypeScript 浏览器代理让模型在持久 REPL 中直接编写 Python 操作原生 Chrome DevTools Protocol (CDP)，基于 Pydantic AI 构建。提供三种使用路径：全托管云代理、CLI、Python 库，均可驱动云浏览器或本地浏览器。默认走 Browser Use 网关模型与云浏览器（一个 key 同时计费模型与浏览器）；也支持本地浏览器搭配任意模型。MIT 许可，支持 MCP 服务器、结构化输出、自定义工具、域名限制、运行后判定等。README 声明在 Stealth Bench V2 达 97.6%。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 49,361 位贡献者
- 涨星:近 1 天 **+173**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 45(100 个 release)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 模型写 Python + REPL + 原生 CDP 构成代理核心
- 三种路径：托管云代理、CLI、Python 库
- 支持 MCP（--mcp 提供 browser_exec 工具）
- 内置 ChatOpenAI/ChatAnthropic/ChatGoogle，或任意 Pydantic AI 模型字符串

## 适用场景

- 让 agent 在真实浏览器中完成订票、填表等网页任务
- 在自己的 Python 代码中本地运行浏览器代理
- 通过 Claude Code 等 agent 安装 browser-use 技能自动执行浏览器任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: **Browser Use is stealth browser infrastructure for AI agents.** 97.6% on Stealth Bench V2 (Dec 8, 2026). #1 on Bro
> L76: > **browser-use 1.0.** The agent writes Python against raw CDP in a persistent REPL, on Pydantic AI. Coming from 0.

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-use 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 121635 --> 124435
    line [121868, 122067, 122149, 122227, 122273, 122347, 122438, 122545, 122678, 122758, 122820, 122896, 122993, 123150, 123218, 123275, 123337, 123408, 123552, 123629, 123761, 123836, 123906, 123979, 124060, 124127, 124202]
```

2026-11-25 121,868 → 2026-12-24 124,202（+2,334）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `40a6f9d13a34` · [字段定义](../../DATASET.md)*
