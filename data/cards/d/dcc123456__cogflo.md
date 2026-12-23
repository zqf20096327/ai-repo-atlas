# dcc123456/cogflo

⭐ 63 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dcc123456/cogflo) · [官网](https://dcc123456.github.io/cogflo/) · 个人维护 · 中文 README

**给浏览器用户的 AI 自动化扩展：自然语言驱动网页操作**

面向 Chrome/Firefox 的浏览器自动化扩展（前身为 browser-copilot）：侧边栏 agent 读取当前页面并执行点击、填表、滚动、切换标签等操作；提供 56 种 block 的可视化工作流编辑器、定时任务（once/daily/weekly/cron）、技能、工作流市场、飞书/Lark 推送，以及让 Claude Code 等 coding agent 通过 MCP 驱动本地 Chrome。支持任意 OpenAI 兼容端点，数据保存在本地；模型需支持 function calling 才能操作页面。安装需 Chrome 116+，源码构建需 Node.js 20+ 与 pnpm。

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

- 自然语言侧边栏 agent，可在真实登录会话中走完整个流程（如 checkout）
- 56 种 block 的可视化工作流编辑器，支持录制、AI 生成与定时 cron 运行
- MCP 本地接入，允许 coding agent 驱动真实 Chrome
- 四档自主级别（Chat/只读/半自动/全自动），密码经 get_secret 本地填充、不传给模型

## 适用场景

- 用自然语言让浏览器代填表单、走完下单或配置流程
- 把重复操作录成工作流并定时执行
- 通过飞书/Lark 群机器人远程触发任务
- 让 Claude Code 等 coding agent 操作本地浏览器

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **Cogflo is an AI browser-automation extension for Chrome and Firefox.**
> L22: Open the side panel, ask in plain language, and Cogflo reads the page
> L41: |Integration|MCP local access|Let coding agents such as Claude Code drive your real Chrome|Settings → Local agent a

## 星数曲线

```mermaid
xychart-beta
    title "dcc123456/cogflo 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-12-21 63 → 2026-12-23 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `20f7c766ae54` · [字段定义](../../DATASET.md)*
