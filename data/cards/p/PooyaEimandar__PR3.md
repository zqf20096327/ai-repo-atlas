# PooyaEimandar/PR3

⭐ 3 · Rust · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/PooyaEimandar/PR3) · 个人维护

**移动与桌面的本地私有 AI 运行时**

PR3 是一个开源、隐私优先的个人 AI 运行时，可在手机与桌面离线运行，也可与用户自有计算机组成私有混合模式（配对电脑提供更大模型，手机离线时自行回答）。模型、语音识别与语音均本地执行。安全机制上，模型输出被视为不可信提案，敏感操作需经结构化意图、确定性策略、生物识别审批、一次性能力与哈希链审计日志。内存数据本地可查、可删并带来源记录。由个人维护，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型、语音识别与语音全部本地运行，支持离线使用
- 敏感操作需生物识别审批并记录哈希链审计日志
- 本地可检查、可删除、带来源的私有记忆
- 提供 iOS/Android/macOS/Windows/Linux 预构建包

## 适用场景

- 在手机上离线运行私人 AI 助手
- 让手机借用自有电脑的大模型并在断连时本地兜底
- 需要操作审批与审计日志的 agent 场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: PR3 is an open-source, privacy-first personal AI runtime that works **offline on mobile and desktop**, or **cooperat
> L7: - **Local by default.** The model, speech recognition and voices run on your devices; a paired computer can lend a p

## 星数曲线

```mermaid
xychart-beta
    title "PooyaEimandar/PR3 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `89d04929bf2b` · [字段定义](../../DATASET.md)*
