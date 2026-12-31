# itsflownium/mercury-hermes-rust-rewrite

⭐ 255 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/itsflownium/mercury-hermes-rust-rewrite) · 个人维护

**Hermes Agent 桌面应用的 Rust 原生重写版**

以 Rust 重写的 Hermes Agent 桌面应用，支持 Windows/macOS/Linux，内置 Reliquary 持久记忆（项目与个人记忆分开存储）、可逐文件审阅的 /learn 技能变更审批、本地语音识别（Windows/Linux 支持唤醒词），并内嵌 Herdr 终端与会话后台网关。提供各平台安装包，可从源码构建。为社区独立项目，非 Nous Research 官方发布；README 给出与原版 Hermes Desktop 的资源占用对照表，并说明功能差异（如插件兼容范围、消息渠道捆绑情况）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Rust 实现，无需 Electron 与独立 Python 后端
- 内置 Reliquary 持久记忆，支持追溯决策来源对话
- /learn 技能变更逐文件审阅后才生效
- 支持流式聊天、工具审批、子代理、技能与 MCP、定时任务与 webhook

## 适用场景

- 在本地桌面运行 Hermes Agent 且不想安装 Electron 与 Python 后端
- 将旧 Hermes 聊天记录导入并继续使用
- 通过 /learn 定制个人写作规范类技能并审阅后启用

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **Mercury is a native Rust desktop app and agent engine for Hermes. No Electron and no separate Python backend to in
> L67: - **Core desktop workflows:** Streaming chats, attachments, tool approvals, subagents, skills and MCP, scheduled ro

## 星数曲线

```mermaid
xychart-beta
    title "itsflownium/mercury-hermes-rust-rewrite 星数(近 20 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 276
    line [36, 37, 38, 133, 167, 178, 183, 193, 205, 220, 224, 226, 229, 231, 240, 244, 246, 248, 253, 255]
```

2026-12-06 36 → 2026-12-31 255（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `52ee99cd2937` · [字段定义](../../DATASET.md)*
