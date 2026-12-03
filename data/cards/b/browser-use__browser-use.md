# browser-use/browser-use

⭐ 122,545 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/browser-use/browser-use) · [官网](https://browser-use.com) · 组织维护

**开源浏览器 agent：给任务由模型在真实浏览器中完成**

提供三种使用方式：全托管云端 agent、CLI、开源 Python 库；三者都可驱动云浏览器，CLI 与库还能驱动本地浏览器。核心机制是让 LLM 在持久 REPL 中编写 Python，通过原始 Chrome DevTools Protocol 操控浏览器，基于 Pydantic AI 构建。内置结构化输出、文件上传下载、敏感数据打码、域名限制、自定义工具、运行结果 judge 评估与匿名遥测。默认使用官方网关模型与云浏览器，需 API key；MIT 许可。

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

- 模型在持久 REPL 中编写 Python，经原始 CDP 操控浏览器
- 支持内置 ChatAnthropic/ChatGoogle 及任意 Pydantic AI 模型字符串（如 groq）
- 本地 Chrome/Chromium/Edge 或云浏览器多模式驱动（headless、profile、live view）
- judge 机制对每次运行给出 success/failure_reason/prompt_injection_detected 判定

## 适用场景

- 让 agent 自动完成网页上的多步操作任务
- 从自己的 Python 代码中运行浏览器 agent
- 通过 CLI 让编码 agent 安装并驱动浏览器

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: The open-source browser agent. Give it a task and the model does it in a real browser by writing Python: one persis
> L46:  Three ways to use Browser Use: the hosted V4 agent, the Browser Use CLI, or the open source Python library. All th

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-use 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 118688 --> 122895
    line [119586, 119658, 119757, 119038, 120328, 120583, 120730, 120840, 120944, 121013, 121103, 121230, 121319, 121435, 121515, 121613, 121673, 121761, 121868, 122067, 122149, 122227, 122273, 122347, 122438, 122545]
```

2026-10-31 119,586 → 2026-12-03 122,545（+2,959）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `55e89a820dac` · [字段定义](../../DATASET.md)*
