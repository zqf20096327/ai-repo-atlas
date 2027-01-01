# HedayatFarahi/customs

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/HedayatFarahi/customs) · [官网](https://hedayatfarahi.github.io/customs/) · 个人维护

**拦截 AI Agent 网页搜索中夹带猜测值的本地检查工具**

以 hook 形式嵌入 Claude Code、Codex、Gemini CLI、OpenCode、Grok Build 等编码 Agent，在网页搜索发出前检查其中是否含有用户未提供的金额或预设结论的措辞，支持 block/warn/rewrite 三种处置模式，也可通过 customs check 函数供自有 Agent 调用；另提供 skill 形式给 Claude 聊天界面。单文件 customs.py 实现、无依赖、本地运行；限制包括只查数字与带倾向的词、不覆盖终端搜索、仅作用于 Agent 的搜索工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- block/warn/rewrite 三种处置模式，customs mode 一条命令切换
- 一条安装脚本自动接入 Claude Code、Codex、Gemini CLI、OpenCode、Grok Build
- 单文件 customs.py、无依赖、本地运行，不外发数据
- Python API：from customs import check 可嵌入自有 Agent

## 适用场景

- 让 Claude Code 等编码 Agent 做网络调研时不把自猜的价格当成事实去搜索
- 在自己的 Agent 流程里对搜索词做猜测值检测
- 用 customs report 查看会话中 Agent 带猜测搜索的次数

## 场景标签

 · 领域:AI Agent 工具/可靠性

## 证据(README 行号)

> L3: **customs catches guesses in your AI agent's web searches.**
> L187: It checks web search, web fetch and MCP search tools (Exa, Tavily, Perplexity, Brave, Kagi).

## 星数曲线

```mermaid
xychart-beta
    title "HedayatFarahi/customs 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `28973090c0ab` · [字段定义](../../DATASET.md)*
