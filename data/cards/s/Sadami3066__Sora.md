# Sadami3066/Sora

⭐ 72 · Kotlin · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Sadami3066/Sora) · 个人维护 · 中文 README

**跨 Android 与桌面的本地优先个人 AI 代理，可自托管 Relay 协调多设备**

跨设备的个人 AI 代理：包含原生 Android 客户端、Windows/macOS/Linux 桌面工作台、无头 Host CLI，以及可选的自托管 Relay 用于设备配对、任务委托与记忆同步。内置 Bot（独立配置/对话/记忆）、Orch 协调器、长期记忆查看编辑、MCP 与插件体系；Android 侧提供 Alpine Linux 环境与虚拟显示器运行任务。数据、API key 与记忆默认本地存储，无内置遥测；模型通过 API key、OAuth 或自定义端点接入，本地模型可将推理保留在自有硬件。项目处于活跃开发中，Team 协作等功能尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Bot/Orch 分离协调与执行，Bot 各自持有配置、模型与记忆
- 可选自托管 Relay 支持电脑↔手机↔手机双向任务委托与记忆增量同步
- Android 内置 Alpine Linux 环境与虚拟显示器，可后台执行任务
- 本地优先：对话、API key、长期记忆默认存本地，无内置遥测

## 适用场景

- 在手机与电脑间委托和跟进长任务（构建、脚本、自动化）
- 管理日常事务：邮件、知识库、订票、打车等插件操作
- 让 Android 侧通过屏幕工具辅助操作微信等应用
- 在无头服务器部署 Host 用 CLI/JSON-RPC 接入工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Sora is a cross-device Personal Super Agent for individual use. It includes a native Android client, a desktop work
> L26: Chat history, API keys, and long-term memory are stored locally by default. **Sora has no built-in daily-active-use
> L30: > **Project status.** Sora is under active development. Android and desktop already support local agent tools, sepa

## 星数曲线

```mermaid
xychart-beta
    title "Sadami3066/Sora 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 57 --> 73
    line [58, 60, 65, 70, 71, 72]
```

2026-11-30 58 → 2026-12-07 72（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `67b00bae1fd1` · [字段定义](../../DATASET.md)*
