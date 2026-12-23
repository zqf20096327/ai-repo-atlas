# microsoft/FSQ

⭐ 31 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/FSQ) · 组织维护 · 中文 README

**让 AI 操作真实应用并回放验证结果的自动化测试工具**

FSQ 提供基于证据的 AI UI 自动化测试：用户描述目标与预期，AI 在真实应用（Web、Android、Windows、macOS）上执行操作并核验结果，生成含截图、动作时间线与报告的可回放证据。提供 Coding Agent（Skill 接入）与 FSQ UI 两种等价使用路径，Cases 保存为项目内 fsq-tests/ 文件，支持 fsq case test 重放。需要 Python 3.11+、已配置的 Provider 与显式选定模型。当前为 Alpha 状态，证据留存本地且可能包含隐私数据。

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

- AI 操作真实应用并以截图、动作与报告形式留存证据
- Coding Agent 与 FSQ UI 两条等价使用路径
- Case 以文件形式保存，可用 fsq case test 对文件或目录重放
- AndroidWorld 基准测试 95.69%（111/116, pass@1）

## 适用场景

- 对 Web、Android 或桌面应用编写自然语言描述的自动化验收测试
- 重放已保存的 Case 并检查截图与报告证据
- 在 CI 或本地工作流中验证应用行为是否符合预期

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Describe a goal. Test the real app.
> L5:  Describe what to do and what should happen. Let AI operate the real app and verify the outcome. Inspect screenshots
> L50: Choose **Coding Agent** or **FSQ UI**—equal paths to one test and evidence review. You need **Python 3.11+**,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FSQ 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-24 30 → 2026-12-23 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bb1211e0c068` · [字段定义](../../DATASET.md)*
