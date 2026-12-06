# gregyuzik/AskKit

⭐ 3 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/gregyuzik/AskKit) · [官网](https://swiftpackageindex.com/gregyuzik/AskKit) · 个人维护

**SwiftUI 应用的 AI 问答界面库，基于 Apple 基础模型回答应用数据问题**

为 SwiftUI 应用提供完整的 Ask 屏幕组件：读者用自己的话询问应用内数据，回答须基于应用工具返回的内容（无检索支撑的回答默认不展示）。通过 Private Cloud Compute 与设备端模型自动分级调度，工具可提出需读者确认的操作。提供流式回答、结果卡片、追问建议、聊天历史与 Mac 菜单，支持 25 种语言、VoiceOver、Dynamic Type 与 Reduce Motion。无第三方依赖、无分析采集。当前版本 0.x，次版本更新可能破坏 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 AskDomain 协议接入：引擎 AskCore 与界面 AskUI 分层提供
- 回答默认须有数据检索支撑，模型不搜索时应用代搜并重问
- Private Cloud Compute 优先、设备端模型兜底的自动分级
- 调试构建与模拟器默认避开 PCC 每日配额

## 适用场景

- 让用户用自然语言查询自己应用内的数据
- 为应用添加基于数据的对话式问答界面
- 通过工具提案让用户确认执行操作（如添加提醒）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: **An Ask screen for SwiftUI apps, on Apple's Foundation Models.** Readers ask about your app's data in
> L30: - **Both models, chosen for you.** Private Cloud Compute first, the on-device model otherwise, and a
> L34: - **The whole screen.** Streaming answers, tiles for the rows an answer names, follow-ups, chat

## 星数曲线

```mermaid
xychart-beta
    title "gregyuzik/AskKit 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `798de91a3ef9` · [字段定义](../../DATASET.md)*
