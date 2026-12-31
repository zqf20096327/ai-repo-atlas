# matthiasn/lotti

⭐ 1,218 · Dart · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/matthiasn/lotti) · [官网](https://matthiasn.github.io/lotti/) · 个人维护

**端到端加密的个人日志/任务管理应用，内置提议式 AI 助手**

跨 iOS/macOS/Android/Linux/Windows 的个人任务管理、时间追踪与日记应用，数据存于各设备本地 SQLite，经 Megolm 加密的 Matrix 房间在自有设备间同步，服务器只见密文。内置任务/项目/目标/事件/关系等 agent，读取用户记录并提出修改建议，用户逐一确认后生效。应用本身无推理后端，按类别路由到用户自选的模型提供方或本地模型；AI 关闭时仍是完整任务管理器。Linux 完全免费，其他平台基础功能免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 提议、用户确认的写入机制，agent 工作记忆与用户记录分库存储
- 本地 SQLite + Matrix Megolm 端到端加密同步，emoji 校验设备配对
- 本地语音识别：sherpa-onnx（Whisper 等）或 TinyASR 在设备内转写
- LottiGym 用真实 agent 流程测量候选模型表现；同步协议以 TLA+ 建模并夜间模型检查

## 适用场景

- 在自有设备间私密同步任务、日记与时间记录
- 用语音随手记录并自动整理成带清单的任务
- 按生活类别把数据路由到不同 AI 提供方或完全不用 AI

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L43: - **Your AI, your choice — or none.** Lotti has no inference backend. You bring
> L46:  provider. Lotti is a complete task manager, time tracker and journal with AI
> L47:  switched off.

## 星数曲线

```mermaid
xychart-beta
    title "matthiasn/lotti 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1210 --> 1220
    line [1211, 1212, 1213, 1216, 1215, 1214, 1215, 1216, 1217, 1219, 1218, 1218]
```

2026-12-02 1,211 → 2026-12-31 1,218（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `de3cd41bcb41` · [字段定义](../../DATASET.md)*
