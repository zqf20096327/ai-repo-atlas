# itsflownium/mercury-hermes-rust-rewrite

⭐ 256 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/itsflownium/mercury-hermes-rust-rewrite) · 个人维护 · 中文 README

**Hermes Agent 的原生 Rust 桌面客户端，替代 Electron 版**

以 Rust 重写的 Hermes Agent 桌面应用，支持 Windows、macOS、Linux，内置 Reliquary 持久记忆（项目与个人记忆分开存储）、可逐文件审查的 /learn 技能变更、本地语音识别（Windows/Linux）、后台 gateway 保持会话运行，并嵌入 Herdr 终端复用。提供安装包、deb/tar 归档与 mercury-cli 终端聊天界面；兼容 Hermes Agent Plugins v1 与 Python 插件。README 声明非官方 Nous Research 发布，且非对 Hermes 所有集成的 1:1 替代。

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

- 内置 Reliquary 记忆，可追溯决策对应的原始对话
- /learn 起草技能变更，逐文件审查后批准
- Windows/Linux 内置本地语音识别，支持自定义唤醒词
- 提供 mercury-cli 全屏终端界面与原生 gateway

## 适用场景

- 在三大桌面平台运行 Hermes Agent 并持久保存项目记忆
- 让 AI 起草技能并人工审查每一处文件变更后再启用
- 关闭窗口后在后台继续运行聊天任务
- 从 Hermes Desktop 迁移已有聊天记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Mercury is a native Rust desktop app and agent engine for Hermes. No Electron and no separate Python backend to in
> L11: - **Find the conversation behind a decision.** With Reliquary built in, ask why you dropped an approach three weeks
> L73: - **Core desktop workflows:** Streaming chats, attachments, tool approvals, subagents, skills and MCP, scheduled ro

## 星数曲线

```mermaid
xychart-beta
    title "itsflownium/mercury-hermes-rust-rewrite 星数(近 22 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 278
    line [36, 37, 38, 133, 167, 178, 183, 193, 205, 220, 224, 226, 229, 231, 240, 244, 246, 248, 253, 255, 256, 256]
```

2026-12-06 36 → 2027-01-02 256（+220）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8917003925ef` · [字段定义](../../DATASET.md)*
