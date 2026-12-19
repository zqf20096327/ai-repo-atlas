# microsoft/FSQ

⭐ 31 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/FSQ) · 组织维护 · 中文 README

**让 AI 操作真实应用并核验结果的 UI 自动化测试工具**

FSQ 由微软（FSQ Lab）发布的开源 Agent Harness：用户描述目标与预期结果，由 AI 在 Web、Android、Windows、macOS 上操作真实应用，产出截图、动作时间线与运行报告作为证据供事后核查。提供 Coding Agent（Skill）与 FSQ UI 两条等价路径，Case 可发布并回放重测。需要 Python 3.11+、已配置的 Provider 与显式选定模型。当前为 Alpha 状态，接口可能在 1.0 前变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 操作真实应用并输出可核查的执行证据（截图/动作/报告）
- AndroidWorld 基准 95.69%（111/116, pass@1，含披露的任务契约修正与 mode B 条件）
- Case 可发布保存并以 fsq case test 回放复测
- 提供 Coding Agent Skill 与本地 FSQ UI 两种使用路径，凭据仅存本地 Settings

## 适用场景

- 对 Web 页面流程写目标式端到端测试并回放复测
- 在 Android/桌面应用上用自然语言描述目标做自动化验证
- 在 CI 或本地留存失败/不确定结果的证据报告以便排查

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Describe what to do and what should happen. Let AI operate the real app and verify the outcome. Inspect screenshots
> L33: **95.69% (111/116, pass@1)** on AndroidWorld · **Single Model · Strict Budget · 0 App Skills**.
> L50: Choose **Coding Agent** or **FSQ UI**—equal paths to one test and evidence review. You need **Python 3.11+**,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FSQ 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-20 29 → 2026-12-19 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `07a8b43c05f8` · [字段定义](../../DATASET.md)*
