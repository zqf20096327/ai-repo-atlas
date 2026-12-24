# matthiasn/lotti

⭐ 1,217 · Dart · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/matthiasn/lotti) · [官网](https://matthiasn.github.io/lotti/) · 个人维护

**本地优先的个人任务/时间/日志应用，内置多个提案式 AI 助手**

Lotti 是一款个人任务管理、时间追踪与日志应用：语音记录可转为带清单的任务，任务/项目/目标/事件/关系等 agent 读取你的记录并提议修改，每条建议需用户确认后生效。数据存于各设备本地 SQLite，经 Matrix homeserver 做 Megolm 端到端加密同步，服务器只见密文。应用本身无推理后端，用户自带各厂商 API key 或本地模型，可按类别路由到不同 provider，也可完全关闭 AI 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多类 agent（任务/项目/目标/事件/关系）提案、用户逐条确认的工作方式
- 本地 SQLite 存储与经 Matrix/Vodozemac 的端到端加密同步，emoji 校验配对设备
- 语音在设备内经 sherpa-onnx 转写，桌面端也可接本地 Whisper/Voxtral
- 按类别路由到不同 provider，Usage & Impact 统计每次云调用的 token、成本与能耗

## 适用场景

- 在自己的多台设备间加密同步任务与日志，不经第三方可读存储
- 口述语音便签，自动整理为带清单的任务再逐条确认
- 按生活类别把不同数据路由到不同 AI provider 或完全不接 AI

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L8: Lotti is a personal task manager, time tracker and journal. Speak a rambling
> L43: - **Your AI, your choice — or none.** Lotti has no inference backend. You bring
> L164: - **Local:** speech recognition runs inside the app on every platform with

## 星数曲线

```mermaid
xychart-beta
    title "matthiasn/lotti 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1207 --> 1218
    line [1208, 1210, 1209, 1211, 1212, 1213, 1216, 1215, 1214, 1215, 1216, 1217, 1217]
```

2026-11-25 1,208 → 2026-12-24 1,217（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `28c787f0704f` · [字段定义](../../DATASET.md)*
