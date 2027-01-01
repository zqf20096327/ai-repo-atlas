# maikotrindade/mobile-tester-agent

⭐ 121 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/maikotrindade/mobile-tester-agent) · [官网](https://maikotrindade.com/ai/kotlin/android/development/agents/2025/08/19/building-agentic-ai-mobile-tester-koog-kotlin.html) · 个人维护

**开发者用自然语言驱动 LLM agent 对移动端执行 UI 自动化测试**

基于 Kotlin/Ktor 的移动端 UI 测试自动化工具：开发者以自然语言编写测试场景，由 Koog 框架的 AIAgent 逐步推理并通过平台感知的工具层（ADB/UiAutomator）驱动真实设备或模拟器执行。支持 Android、iOS 与 React Native 应用，断言由代码判定（工具调用、最终屏幕、预算）。附带 React 19 + Vite 仪表盘，提供 HTTP API 触发/停止测试及模型配置。运行需 JDK 21、adb、Node 24.15+ 及至少一个 LLM API key。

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

- 自然语言编写场景，Koog AIAgent 逐步推理驱动真实设备/模拟器
- 覆盖 Android、iOS、React Native 三类平台
- 断言由代码判定：工具使用、最终屏幕、预算
- 提供 HTTP API（/run-test、/stop-test、/models 等）与 React 仪表盘

## 适用场景

- 为 Android/iOS/React Native 应用执行自然语言描述的 E2E 测试
- 通过仪表盘或 API 远程触发和停止移动端测试
- 为 Claude/Codex/Gemini/Grok 配置编写和维护 E2E 测试的 AI 技能

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: AI-powered UI test automation for **Android, iOS, and React Native** — author scenarios in natural language, let a 
> L42: A Kotlin/Ktor server receives a scenario, a Koog `AIAgent` reasons step-by-step, and a platform-aware tool layer dr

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eaaed901e555` · [字段定义](../../DATASET.md)*
