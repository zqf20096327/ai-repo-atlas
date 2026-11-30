# dcc123456/browser-copilot

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/dcc123456/browser-copilot) · [官网](https://dcc123456.github.io/browser-copilot/) · 个人维护 · 中文 README

**读页面并代为操作的 Chrome/Firefox AI 侧边栏浏览器自动化扩展**

以浏览器扩展形式运行的 AI 自动化助手：侧边栏读取当前页面并按用户授权执行点击、填表、切换标签等操作；含 56 种块类型的工作流编辑器、定时任务（cron）、工作流市场、飞书/Lark 集成及本地 MCP 服务器供 Claude Code 等编码代理驱动真实浏览器。模型侧支持任意 OpenAI 兼容端点（预设 DeepSeek/Ollama 等），要求模型支持 function calling。四档自主级别从纯对话到全自动，风险操作默认需确认。Chrome 需 116+，Firefox 需 128+ 未签名构建。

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

- 自然语言代理读取页面并执行点击/填表/切换标签等操作
- 56 种块类型的工作流编辑器，支持录制、AI 生成与定时 cron 触发
- 本地 MCP 服务器使 Claude Code 等编码代理可驱动真实浏览器
- 四档自主级别；密码经 get_secret 本地填充，模型不可见

## 适用场景

- 按已保存资料自动填写网页表单
- 把重复操作录制或生成为一键工作流并定时执行
- 让编码代理通过 MCP 操控本机真实浏览器会话
- 结合已登录会话走完整个下单或配置流程

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Browser Copilot is an AI browser-automation extension for Chrome and Firefox.**
> L13: your existing tabs and login sessions, supports any OpenAI-compatible model,
> L33: |Integration|MCP local access|Let coding agents such as Claude Code drive your real Chrome|Settings → Local agent a

## 星数曲线

```mermaid
xychart-beta
    title "dcc123456/browser-copilot 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-27", "2026-11-28", "2026-11-30"]
    y-axis "stars" 35 --> 54
    line [37, 36, 45, 47, 48, 49, 51, 52, 51, 53, 53]
```

2026-10-28 37 → 2026-11-30 53（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `afb71ad2963b` · [字段定义](../../DATASET.md)*
