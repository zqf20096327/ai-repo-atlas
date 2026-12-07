# dcc123456/browser-copilot

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/dcc123456/browser-copilot) · [官网](https://dcc123456.github.io/browser-copilot/) · 个人维护 · 中文 README

**Chrome/Firefox 浏览器 AI 侧边栏助手：读取页面并代为操作，支持工作流录制与重放**

浏览器扩展形式的 AI 自动化助手：用户在侧边栏用自然语言下达指令，agent 读取当前页面并执行点击、填表、滚动、切换标签等操作，全程在真实浏览器与既有登录态下运行。提供四档自治级别（纯聊天/只读/半自动需批准/全自动），风险操作需一键确认。含 56 种 block 的工作流编辑器（录制/AI 生成/手动搭建）、定时任务、市场分享、飞书/Lark 推送，并提供本地 MCP 服务器供编码 agent 驱动浏览器。模型侧支持任意 OpenAI 兼容端点（含本地 Ollama），需模型支持 function calling，数据保存在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 agent 在真实浏览器中读取页面并执行操作，四档自治级别可切换
- 56 种 block 类型的工作流编辑器，支持录制、AI 生成与手动构建
- 本地 MCP 服务器让 Claude Code 等编码 agent 驱动真实 Chrome
- 支持任意 OpenAI 兼容模型端点，含本地 Ollama/LM Studio

## 适用场景

- 在当前页面上用自然语言完成结账、表单填写等流程
- 把重复操作录制成工作流定时执行并串联上下游输出
- 将共享工作流发布到市场或安装他人工作流
- 让 Claude Code 等编码 agent 通过 MCP 驱动本地浏览器

## 场景标签

`浏览器自动化` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Browser Copilot is an AI browser-automation extension for Chrome and Firefox.**
> L13: your existing tabs and login sessions, supports any OpenAI-compatible model,
> L27: |Chat|AI side panel|Reads the page and acts: clicks, fills, scrolls, switches tabs, and runs the whole flow|Toolbar

## 星数曲线

```mermaid
xychart-beta
    title "dcc123456/browser-copilot 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-07"]
    y-axis "stars" 35 --> 54
    line [36, 45, 47, 48, 49, 51, 52, 51, 53, 53]
```

2026-11-07 36 → 2026-12-07 53（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f64236289902` · [字段定义](../../DATASET.md)*
