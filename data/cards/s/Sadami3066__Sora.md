# Sadami3066/Sora

⭐ 82 · Kotlin · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Sadami3066/Sora) · [官网](https://sadami3066.github.io/Sora/zh/) · 个人维护 · 中文 README

**跨 Android/桌面/自建 Relay 的本地优先个人 AI Agent**

Sora 是一个本地优先的多设备个人 AI Agent 系统，覆盖 Android、Windows/macOS/Linux 桌面与无头 Linux 服务器。每个 Bot 维持单一连续会话，带独立 AGENTS.md、模型选择、MCP 服务器与记忆范围；支持跨设备群组 @ 路由与并行回复、桌面端每 Bot 工作台（文件预览、可接管的内嵌浏览器、远程 PTY 终端）、Android 端 proot Alpine 工作区与签名插件。对话存本地 JSONL，Memory v3 存本地 SQLite，无遥测；跨设备经自托管 Relay v2 桥接。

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

- 每 Bot 独立会话、MCP 服务器、工具审批与记忆范围隔离
- 跨设备群组：@ 路由、并行流式回复与定向定时器
- 42+ 模型提供商接入，支持自定义 OpenAI 兼容与本地端点
- 本地优先存储：JSONL 会话与 SQLite Memory v3，零遥测

## 适用场景

- 在手机与 PC 之间让多个 Bot 共处一个群组协作完成任务
- 通过桌面工作台查看代码 diff 并随时接管 Agent 的浏览器操作
- 用自托管 Relay 把手机、PC 与 GPU 服务器组成设备网格

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ### Local-First Cross-Device Personal Super Agent
> L28: Sora brings **Personal Memory**, **Coding & Workspace Execution**, and **Cross-Device Orchestration** into one loca
> L101: - **42+ Model Providers.** Built-in API key and OAuth flows plus custom OpenAI-compatible and local model endpoint

## 星数曲线

```mermaid
xychart-beta
    title "Sadami3066/Sora 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 56 --> 84
    line [58, 60, 65, 70, 71, 72, 79, 80, 81, 82, 82]
```

2026-11-30 58 → 2026-12-17 82（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `83d68af0bcad` · [字段定义](../../DATASET.md)*
