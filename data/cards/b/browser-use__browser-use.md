# browser-use/browser-use

⭐ 124,766 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/browser-use/browser-use) · [官网](https://browser-use.com) · 组织维护

**给 AI agent 提供隐身浏览器基础设施的 Python 库**

开源浏览器 agent：给 agent 一个任务，模型在真实浏览器中以持久 REPL 编写 Python、借助浏览器辅助函数与原始 Chrome DevTools Protocol (CDP) 驱动浏览器完成任务。提供三种使用方式：全托管云 agent、CLI、Python 库；可驱动云端浏览器或本地 Chrome/Chromium。基于 Pydantic AI，默认模型 bu-4.0，支持自定义模型、结构化输出、文件上传下载、敏感数据遮蔽、域名限制、MCP 服务器与运行后 judge 评估。MIT 许可，要求锁定精确版本号。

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

- agent 通过持久 REPL 写 Python 驱动原始 CDP 操作真实浏览器
- 支持云浏览器、本地 Chromium、用户已开 Chrome 等多种浏览器模式
- 内置 MCP 服务器（browser_exec/browser_screenshot 等四个工具）
- 运行后 judge 评估、结构化输出、域名限制与敏感数据替换机制

## 适用场景

- 让 agent 自动完成网页预订、填表等浏览器任务
- 自动化日常浏览器操作流程
- 在自己的代码中嵌入浏览器 agent 能力
- 通过 MCP 把浏览器操作接入其他 agent 工具

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: Give the agent a task and the model does it in a real browser by writing Python: one persistent REPL, the browser-h
> L46:  Three ways to use Browser Use: the hosted V4 agent, the Browser Use CLI, or the open source Python library. All th
> L76: > **browser-use 1.0.** The agent writes Python against raw CDP in a persistent REPL, on Pydantic AI. Coming from 0.

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-use 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 122470 --> 124974
    line [122678, 122758, 122820, 122896, 122993, 123150, 123218, 123275, 123337, 123408, 123552, 123629, 123761, 123836, 123906, 123979, 124060, 124127, 124202, 124277, 124347, 124419, 124497, 124651, 124713, 124766, 124766]
```

2026-12-04 122,678 → 2027-01-02 124,766（+2,088）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4d1f660feb67` · [字段定义](../../DATASET.md)*
