# JoseGalRe/openchamber-extension-antigravity

⭐ 15 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JoseGalRe/openchamber-extension-antigravity) · 个人维护

**在 OpenChamber 中运行 Google Antigravity 并展示 Gemini 用量配额的扩展**

一个 OpenChamber 扩展，捆绑 opencode-plugin-antigravity-acp 插件，通过官方 agy CLI 的 acp 接口把 OpenCode 连接到 Google Antigravity agent：OpenCode 提供工具与对话界面，Antigravity 运行 agent。提供 Antigravity 面板（登录/登出、维护、MCP 与插件管理、诊断）、Usage 页的 Gemini 5 小时与每周配额卡片，以及 Work Status 集成；读取方式优先 agy usage --json。要求 OpenChamber 2.10.2+、agy 1.5.32+，PATH 上需有 Node.js 才能共享工具。声明为独立社区项目，未获 Google 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 agy acp 将 OpenCode 接入 Google Antigravity agent
- Usage 页展示 Gemini 5h 与每周配额窗口及重置时间
- 面板提供登录、维护、MCP/插件管理与诊断功能
- 多语言界面（跟随 OpenChamber 语言标签，可自行添加翻译）

## 适用场景

- 在 OpenChamber 里用 OpenCode 的工具驱动 Antigravity agent
- 监控自己 Google 账号的 Gemini 配额用量与重置时间
- 管理 agy CLI 的登录、更新与插件校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Run the official Google Antigravity agent in OpenChamber, manage `agy` from the Antigravity panel, and see your
> L19: connects OpenCode to `agy acp`. Antigravity runs the agent; OpenCode shows the conversation and provides tools.
> L24:  openchamber-extension-antigravity architecture: OpenChamber runs the Antigravity panel, Usage card, local service,

## 星数曲线

```mermaid
xychart-beta
    title "JoseGalRe/openchamber-extension-antigravity 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 16
    line [6, 7, 10, 11, 13, 14, 15, 15]
```

2026-12-21 6 → 2027-01-02 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3f4876b46e36` · [字段定义](../../DATASET.md)*
