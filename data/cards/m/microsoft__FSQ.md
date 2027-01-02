# microsoft/FSQ

⭐ 31 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/FSQ) · [官网](https://microsoft.github.io/FSQ/) · 组织维护 · 中文 README

**AI 录制、零 LLM 严格回放的可审计 UI 自动化测试工具**

FSQ 提供 Web/Android/iOS/Windows/macOS 五个平台的 UI 自动化测试：用自然语言描述目标后由 AI 操作真实应用并录制为可评审的 .fsq.yaml Case；CI 中按步骤确定性回放，默认零模型调用，并持久化截图、UI 状态与离线 HTML/JSON/JUnit 证据报告。AI 录制需配置 Provider 与显式模型；回放无需 API key。当前为 Alpha 状态，要求 Python 3.11+，目标平台各有前置条件（如 Android 需 ADB/Node.js/JDK/SDK）。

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

- AI 探索录制（fsq case create）生成可版本管理的 YAML Case
- 零 LLM 严格回放（fsq case test），CI 输出 JUnit XML 与 Markdown
- fsq.report/v1 离线 HTML 证据包：截图、UI 状态、事件与断言分离
- 支持 Web/Android/iOS/Windows（含托管 Sandbox）/macOS 五平台

## 适用场景

- 把 UI 回归测试以确定性回放接入 CI 流水线
- 用自然语言让 AI 操作真实 App 录制跨应用测试用例
- 在 Windows Sandbox 中隔离重复执行 UI 测试并留档证据
- 为 Android 应用批量执行设备端 E2E 验证并导出报告

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Describe a goal. Record once with AI. Replay strictly with zero LLM in CI.
> L33: - **Zero-LLM strict replay in CI (`fsq case test`):** Replay unchanged Cases step-by-step with zero model calls (un

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FSQ 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-03 30 → 2027-01-02 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `713caa057695` · [字段定义](../../DATASET.md)*
