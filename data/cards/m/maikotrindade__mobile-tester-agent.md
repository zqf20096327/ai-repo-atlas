# maikotrindade/mobile-tester-agent

⭐ 120 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/maikotrindade/mobile-tester-agent) · [官网](https://maikotrindade.com/ai/kotlin/android/development/agents/2025/08/19/building-agentic-ai-mobile-tester-koog-kotlin.html) · 个人维护

**用自然语言驱动真实设备跑移动端 UI 自动化测试的 LLM Agent 工具**

基于 Kotlin/Ktor 的移动端 UI 测试自动化服务：用户以自然语言编写测试场景，内置的 Koog AIAgent 逐步推理，通过平台工具层（ADB/UiAutomator）在真实 Android/iOS/React Native 设备或模拟器上执行操作；断言由代码判定（工具使用、最终界面、预算）。附带 React + Vite 仪表盘，支持通过 HTTP API 触发/停止测试、管理模型与 API key。运行需 JDK 21、adb、Node，以及至少一个 LLM API key。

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

- 自然语言编写场景，Koog AIAgent 驱动真实设备/模拟器执行测试
- 覆盖 Android、iOS、React Native 三类被测应用
- HTTP API（/run-test、/stop-test、/models、/api-keys、/config）与 React 仪表盘
- 断言由代码规则判定，附 AI Skills 用于编写和维护 E2E 测试

## 适用场景

- 为 Android/iOS 应用编写自然语言 E2E 测试并自动执行
- 在 CI 或本地环境对 React Native 应用做回归测试
- 通过仪表盘配置被测应用标识并监控测试运行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: AI-powered UI test automation for **Android, iOS, and React Native** — author scenarios in natural language, let a 
> L19: **Prerequisites:** JDK 21, Android Platform Tools (`adb`), Node 24.15+ for the dashboard, one LLM API key (DeepSeek
> L42: A Kotlin/Ktor server receives a scenario, a Koog `AIAgent` reasons step-by-step, and a platform-aware tool layer dr

## 星数曲线

```mermaid
xychart-beta
    title "maikotrindade/mobile-tester-agent 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 111 --> 121
    line [112, 113, 114, 115, 116, 118, 119, 120, 120]
```

2026-11-26 112 → 2026-12-25 120（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cecf22e55efb` · [字段定义](../../DATASET.md)*
