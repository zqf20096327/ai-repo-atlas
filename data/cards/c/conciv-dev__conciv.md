# conciv-dev/conciv

⭐ 12 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/conciv-dev/conciv) · [官网](https://conciv.dev) · 组织维护

**嵌入运行中应用的 AI 开发代理：聊天、操控页面、跑测试**

通过 Vite/Next.js/webpack/Rspack 构建插件，在开发预览页面注入一个 conciv 控件，连接本地运行的代理引擎（默认驱动 Claude Code，可切换 Codex/OpenCode/Gemini CLI/Pi）。代理可读取页面、点击填表、检查 React props/state、编辑源码并运行 Vitest/Playwright 测试，结果以卡片形式在应用内呈现。仅用于开发环境，不进入生产包；引擎只绑定 127.0.0.1，首次连接需终端打印的 6 位配对码。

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

## 能力要点

- 在运行中的应用内与代理对话，代理可见并操控当前页面
- harness 无关：Claude Code、Codex、OpenCode、Gemini CLI、Pi 共用一个能力接口
- 插件系统可为代理添加新工具、结果卡片与面板，支持热加载
- 内建审批机制：代理请求权限时在会话中批准或拒绝

## 适用场景

- 开发时在应用页面内直接与编码代理交互调试
- 让代理点击、填表并预览 DOM 修改
- 在应用内实时查看 Vitest/Playwright 测试结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: **conciv** puts an AI dev agent inside the app you are already running. Add conciv to your Vite, Next.js, webpack o
> L36: It's **dev-only** (never shipped to production) and **harness-agnostic**: it drives a real coding CLI under the hoo

## 星数曲线

```mermaid
xychart-beta
    title "conciv-dev/conciv 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-23"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-10 10 → 2026-12-23 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5c75729d6f58` · [字段定义](../../DATASET.md)*
