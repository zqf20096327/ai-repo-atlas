# ai-dashboad/flutter-skill

⭐ 418 · Dart · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ai-dashboad/flutter-skill) · [官网](https://ai-dashboad.github.io/flutter-skill/) · 组织维护

**AI Agent 跨 10 平台的 E2E 测试 MCP 服务器（253 工具）**

通过 MCP 协议把 AI Agent（Claude、Cursor、Windsurf、Copilot 等）接入运行中的应用，让 Agent 以自然语言驱动测试：截屏、点击、输入、断言、导航，无需编写测试代码。提供两种模式：MCP stdio 模式面向 IDE/Agent 集成，HTTP serve 模式面向 CLI、自动化与 CI/CD。覆盖 Flutter、React Native、iOS、Android、Web、Electron、Tauri、KMP、.NET MAUI 等 10 个平台，各平台需引入对应 SDK（Flutter 为 2 行初始化代码）。使用 Chrome Accessibility Tree 输出结构化页面摘要以减少 token 消耗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 253 个 MCP 工具，覆盖截图、交互、断言、网络 mock、视觉回归等类别
- 支持 10 个平台，每平台提供对应 SDK（如 sdks/android、sdks/ios）
- 基于 Accessibility Tree 的 page_summary（约 200 tokens/页）与单次 5+ 批量动作
- 支持录制导出为 Playwright、Cypress、XCUITest、Espresso 等格式

## 适用场景

- 用自然语言让 AI Agent 探索应用界面并报告 bug
- 在 CI/CD 流水线中以 HTTP serve 模式做自动化测试
- 为 Flutter/React Native 等跨平台应用做无测试代码的 E2E 验证

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  10 platforms. Zero test code. One MCP server.
> L37: - 🔌 **Connects any AI agent** (Claude, Cursor, Windsurf, Copilot, OpenClaw) directly to your running app via MCP
> L103: Works with any MCP-compatible AI tool. One config line:

## 星数曲线

```mermaid
xychart-beta
    title "ai-dashboad/flutter-skill 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 410 --> 421
    line [411, 412, 413, 414, 415, 417, 418, 419, 420, 418, 418]
```

2026-11-22 411 → 2026-12-21 418（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b5e3c09050f4` · [字段定义](../../DATASET.md)*
