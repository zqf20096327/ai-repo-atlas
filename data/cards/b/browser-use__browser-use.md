# browser-use/browser-use

⭐ 122,896 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/browser-use/browser-use) · [官网](https://browser-use.com) · 组织维护

**开源浏览器 Agent 基础设施：模型写 Python 驱动真实浏览器完成任务**

提供三种使用方式：全托管云 Agent、CLI、开源 Python 库，三者均可驱动云浏览器，CLI 与库还可驱动本地 Chrome/Chromium/Edge。核心机制是模型在持久 REPL 中针对原始 CDP 编写 Python，构建于 Pydantic AI 之上。功能包括自定义工具、结构化输出、文件上传下载、域名限制、敏感数据脱敏、运行后判定（judge）、MCP 服务与匿名遥测。默认走 Browser Use 云网关与云浏览器，需 API key；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 49,361 位贡献者
- 涨星:近 1 天 **+173**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 45(100 个 release)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 模型在持久 REPL 中针对原始 CDP 编写 Python 驱动浏览器
- 内置 ChatAnthropic/ChatGoogle，并兼容任意 Pydantic AI 模型字符串（如 groq）
- 提供 MCP 服务器（browser-use --mcp）暴露 browser_exec 工具
- 运行后 judge 机制输出 success/failure_reason/prompt_injection_detected 等判定

## 适用场景

- 让 agent 在真实浏览器中完成订票、预约等网页操作任务
- 在自己的 Python 代码中以库形式运行浏览器 agent
- 通过 MCP 把浏览器操作能力接入其他 agent 框架
- 批量自动化网页任务并获取结构化结果与成本统计

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: The open-source browser agent. Give it a task and the model does it in a real browser by writing Python: one persis
> L46:  Three ways to use Browser Use: the hosted V4 agent, the Browser Use CLI, or the open source Python library. All th
> L74: > **browser-use 1.0.** The agent writes Python against raw CDP in a persistent REPL, on Pydantic AI. Coming from 0.

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-use 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 120072 --> 123152
    line [120328, 120583, 120730, 120840, 120944, 121013, 121103, 121230, 121319, 121435, 121515, 121613, 121673, 121761, 121868, 122067, 122149, 122227, 122273, 122347, 122438, 122545, 122678, 122758, 122820, 122896, 122896]
```

2026-11-08 120,328 → 2026-12-08 122,896（+2,568）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d2eecbe07f61` · [字段定义](../../DATASET.md)*
