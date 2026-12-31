# JemaOS/hermes-onyx

⭐ 15 · Kotlin · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/JemaOS/hermes-onyx) · [官网](https://jemaos.github.io/hermes-onyx/) · 组织维护

**自托管 Hermes agent 的 Android 客户端：流式聊天、机器人房间、免提语音**

面向自行运行 Hermes Dashboard 的用户的 Android 应用：将手机变为自有 agent 的遥控器，提供 SSE 流式对话、多机器人档案与互相回答的房间、免提语音（支持打断与轮次）、远程桌面视图、文件/终端/Kanban/Cron 等服务器面板访问。不含内置账号与密钥，不收集遥测，需指向用户已部署的 Hermes Dashboard。提供 F-Droid 仓库分发； Wear OS 与 Android Auto 伴生端见于主题标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSE 流式对话，含工具调用、审批卡与恢复点
- 多机器人与房间：各机器人独立面孔、提示词、工具集与语音
- 免提语音支持 barge-in、停止短语与双语对话（说/答语言分开选择）
- 远程查看并操控服务器机器，命令执行前有审批门

## 适用场景

- 在手机上与自己部署的 Hermes agent 流式对话
- 让多个机器人组成房间互相讨论并人工介入
- 免提语音操控 agent，口袋里即可对话
- 远程查看服务器屏幕并按审批执行命令

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **The Android client for the Hermes agent you run yourself.**
> L20: APK, and no telemetry. You point it at the Hermes Dashboard you already run, and it becomes the remote
> L21: control for your own agents: a chat that streams, a room where several bots answer each other, a voice

## 星数曲线

```mermaid
xychart-beta
    title "JemaOS/hermes-onyx 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-02 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8e5817c51fcf` · [字段定义](../../DATASET.md)*
