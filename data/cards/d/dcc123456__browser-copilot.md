# dcc123456/browser-copilot

⭐ 61 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/dcc123456/browser-copilot) · [官网](https://dcc123456.github.io/browser-copilot/) · 个人维护 · 中文 README

**浏览器 AI 侧边栏助手：对话操控网页并把任务录成可复用工作流**

面向 Chrome/Firefox 的 AI 浏览器自动化扩展，运行在用户真实浏览器与登录会话中：侧边栏对话代理读取页面并执行点击、填表、滚动、切标签等操作；提供 56 种 block 的工作流编辑器、技能录制、定时任务与工作流市场；经本地 MCP 让 Claude Code 等编码代理驱动真实 Chrome。支持任意 OpenAI 兼容模型（含本地 Ollama/LM Studio），模型须支持 function calling 才能操作页面；动作分 Chat/只读/半自动/全自动等自主级别，密码经 get_secret 本地填充不外传。安装需下载 release 手动加载或 Node 20+ 源码构建。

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

- 自然语言代理读取页面并执行点击/填表/滚动/切标签等操作
- 工作流编辑器含 56 种 block，可录制、AI 生成或手工搭建，支持定时任务与市场分享
- MCP 本地接入，让 Claude Code 等编码代理驱动真实 Chrome
- 支持任意 OpenAI 兼容端点（DeepSeek/Ollama/OpenRouter 等）与自主级别控制

## 适用场景

- 让 AI 替我走完整个结账或软件配置流程
- 把重复的浏览器操作录成定时工作流自动执行
- 在侧边栏里直接对着当前页面提问并让它帮我填表
- 让 Claude Code 通过 MCP 操控我真实的浏览器会话

## 场景标签

`浏览器自动化` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Browser Copilot is an AI browser-automation extension for Chrome and Firefox.**
> L16: Open the side panel, ask in plain language, and Browser Copilot reads the page
> L29: |Automation|Workflow editor|56 block types; record, AI-generate, or hand-build|Workflows → Edit|

## 星数曲线

```mermaid
xychart-beta
    title "dcc123456/browser-copilot 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 50 --> 62
    line [51, 52, 51, 53, 55, 59, 61, 61]
```

2026-11-19 51 → 2026-12-18 61（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6500b86279ca` · [字段定义](../../DATASET.md)*
