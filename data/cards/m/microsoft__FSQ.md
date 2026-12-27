# microsoft/FSQ

⭐ 31 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/FSQ) · [官网](https://microsoft.github.io/FSQ/) · 组织维护 · 中文 README

**给测试开发者的 AI 录制、零 LLM 回放的跨平台 UI 测试工具**

FSQ 提供"AI 录制一次、CI 严格回放"的 UI 测试流程：用自然语言描述目标，由 AI 操作真实应用并生成可审查的 .fsq.yaml 用例；回放阶段零 LLM 调用，逐步执行确定性动作与断言，并持久化截图、UI 状态与 HTML/JSON/JUnit 证据报告。覆盖 Web、Android、iOS、Windows、macOS 五平台，各平台有前置条件（Playwright、Appium、ADB、JDK、Node.js、Xcode 等）。当前为 Alpha 状态，AI 探索需配置 Provider 与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言录制生成可版本控制的 .fsq.yaml 用例
- CI 严格回放零 LLM 调用，导出 JUnit XML/Markdown 摘要
- 支持 Web/Android/iOS/Windows/macOS 五平台
- AndroidWorld 基准 95.69% pass@1（单模型、严格预算）

## 适用场景

- 在 CI 中稳定回放 AI 录制的 UI 测试
- 为 Android 应用编写跨 App 的端到端用例
- 在 Windows Sandbox 中隔离重复执行桌面测试

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Describe a goal. Record once with AI. Replay strictly with zero LLM in CI.
> L76: - **Explore and record once (`fsq case create`):** Describe a test goal in natural language, let AI operate the rea

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FSQ 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-28 30 → 2026-12-27 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `19d01ea5a837` · [字段定义](../../DATASET.md)*
