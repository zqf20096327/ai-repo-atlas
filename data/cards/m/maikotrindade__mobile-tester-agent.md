# maikotrindade/mobile-tester-agent

⭐ 121 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/maikotrindade/mobile-tester-agent) · [官网](https://maikotrindade.com/ai/kotlin/android/development/agents/2025/08/19/building-agentic-ai-mobile-tester-koog-kotlin.html) · 个人维护

**开发者用自然语言驱动 LLM agent 测试移动应用 UI**

Kotlin/Ktor 编写的移动 UI 测试自动化工具，支持 Android、iOS 与 React Native：开发者用自然语言编写测试场景，由 Koog 框架的 AIAgent 逐步推理，通过平台感知的工具层（ADB/UiAutomator）在真实设备或模拟器上执行，输出测试报告；断言由代码检查（工具调用、最终屏幕、预算）而非 LLM 判定。提供 React+Vite 仪表盘与 HTTP API（POST /run-test 等），并内置 MCP server 供从 Claude Code、Cursor、Codex 运行测试。运行需 JDK 21、adb 及至少一个 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言场景由 Koog AIAgent 逐步推理驱动设备执行
- 支持 Android、iOS、React Native 三类被测应用
- 提供 HTTP API、React 仪表盘与 MCP server 接入
- 支持 DeepSeek、Gemini、Claude、OpenRouter 及本地 Ollama 多种 LLM 后端

## 适用场景

- 在模拟器或真机上自动化回归测试移动应用 UI
- 为 React Native 应用编写并执行自然语言 E2E 测试
- 从 Claude Code/Cursor 等工具通过 MCP 触发测试并读取报告

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: AI-powered UI test automation for **Android, iOS, and React Native** — author scenarios in natural language, let a 
> L49: A Kotlin/Ktor server receives a scenario, a Koog `AIAgent` reasons step-by-step, and a platform-aware tool layer dr

## 星数曲线

```mermaid
xychart-beta
    title "maikotrindade/mobile-tester-agent 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 113 --> 122
    line [114, 115, 116, 118, 119, 120, 121, 121]
```

2026-12-03 114 → 2027-01-01 121（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1df537ff58c` · [字段定义](../../DATASET.md)*
