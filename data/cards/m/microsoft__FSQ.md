# microsoft/FSQ

⭐ 31 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/FSQ) · [官网](https://microsoft.github.io/FSQ/) · 组织维护 · 中文 README

**AI 录制、零 LLM 重放的跨平台 UI 自动化测试工具**

微软出品的证据优先 UI 测试工具：先用自然语言描述目标，由配置的模型操作真实应用并录制生成可审查的 .fsq.yaml 用例；CI 中按严格模式逐步重放，默认零 LLM 调用，并产出含截图、UI 状态与事件的离线 HTML/JSON/JUnit 报告。覆盖 Web、Android、iOS、Windows（含托管 Sandbox）与 macOS，AndroidWorld 基准为 95.69%。要求 Python 3.11+，各平台另有 Node.js/JDK/Xcode 等前置，当前为 Alpha 状态。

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

- 自然语言录制生成可版本管理的 YAML 用例
- 严格重放零 LLM 调用，导出 JUnit XML 与离线证据报告
- 覆盖 Web/Android/iOS/Windows/macOS 五个平台
- 内置 Windows 托管 Sandbox 隔离重测

## 适用场景

- 把 AI 录制的 UI 用例纳入 CI 做确定性回归测试
- 对 Web 与移动端应用做跨应用流程验证
- 在 Windows Sandbox 中隔离重复执行 UI 测试

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Describe a goal. Record once with AI. Replay strictly with zero LLM in CI.
> L74: - **Explore and record once (`fsq case create`):** Describe a test goal in natural language, let AI operate the rea
> L146: |**Web**|Linux, macOS, Windows|Playwright|Chromium-family browser (`chromium`, Chrome/Edge stable/beta/dev/canary)

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FSQ 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-27 30 → 2026-12-26 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e7caec5c43e1` · [字段定义](../../DATASET.md)*
