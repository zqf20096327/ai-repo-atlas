# browser-use/browser-use

⭐ 124,347 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/browser-use/browser-use) · [官网](https://browser-use.com) · 组织维护

**为 AI agent 提供隐身浏览器基础设施与开源浏览器代理**

开源浏览器代理与配套商业云服务：给 agent 一个任务，由模型在真实浏览器中以持久 REPL、browser-harness 辅助函数和原始 Chrome DevTools Protocol 写 Python 完成操作。提供三种使用方式：全托管云 agent、CLI（可作为 MCP 服务器运行）、Python 库。默认使用官方模型与云浏览器（一个 API key 同时付费于模型与云浏览器），也可配置本地 Chrome/Chromium 并接入自有模型。MIT 许可，要求精确固定版本。支持结构化输出、文件上传下载、按域名限制、自定义工具、运行结果评判与匿名遥测。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 49,361 位贡献者
- 涨星:近 1 天 **+173**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 45(100 个 release)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 模型经持久 REPL 对原始 CDP 写 Python 驱动真实浏览器
- 支持云浏览器、本地 Chromium 或用户已打开的 Chrome 三种浏览器模式
- 内置 ChatAnthropic/ChatGoogle 及任意 Pydantic AI 模型字符串接入
- CLI 可作为 MCP 服务器提供 browser_exec 工具

## 适用场景

- 让 agent 代为完成网页上的预订、填表等操作流程
- 从自己的 Python 代码中运行浏览器代理任务
- 通过 CLI 或 MCP 把浏览器能力接入自己的 agent 工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: This repo is our open-source browser agent. **Browser Use is stealth browser infrastructure for AI agents.** 97.6% 
> L46:  Three ways to use Browser Use: the hosted V4 agent, the Browser Use CLI, or the open source Python library. All th
> L134: Other models: `ChatAnthropic`, `ChatGoogle` (both built in), or any Pydantic AI model string such as `llm='groq:ll

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-use 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 121930 --> 124566
    line [122149, 122227, 122273, 122347, 122438, 122545, 122678, 122758, 122820, 122896, 122993, 123150, 123218, 123275, 123337, 123408, 123552, 123629, 123761, 123836, 123906, 123979, 124060, 124127, 124202, 124277, 124347]
```

2026-11-27 122,149 → 2026-12-26 124,347（+2,198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `530f6953f29f` · [字段定义](../../DATASET.md)*
