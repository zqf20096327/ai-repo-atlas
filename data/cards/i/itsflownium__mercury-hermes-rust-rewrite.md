# itsflownium/mercury-hermes-rust-rewrite

⭐ 220 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/itsflownium/mercury-hermes-rust-rewrite) · 个人维护 · 中文 README

**Hermes Agent 的原生 Rust 跨平台桌面客户端与 agent 引擎**

以 Rust 重写的 Hermes Agent 桌面应用，支持 Windows、macOS 与 Linux，内建 Reliquary 持久记忆（项目与个人记忆分离存储）、可逐文件审查的 /learn 技能变更、本地语音识别与可重连的嵌入式终端。包含 Iced 桌面、profile 网关与内嵌 CPython 的插件宿主；README 声明这是独立社区项目而非 Nous Research 官方发布，并给出与 Hermes Desktop 的体积、内存、进程数等对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内建 Reliquary 记忆：REL/PHY 分层存储、memory_context_retrieval 检索与 create_memory 保存
- /learn 起草技能，需用户在 Skills 页逐文件审查并批准后生效
- 支持 Nous Portal、OpenAI Codex、xAI、MiniMax、Qwen 设备登录与 API key/自定义端点
- 提供安装包/磁盘镜像/归档下载，并支持启动时与每六小时自动检查更新（SHA-256 校验）

## 适用场景

- 在 Windows/macOS/Linux 桌面上运行 Hermes Agent 并持久保存对话记忆
- 通过 /learn 让助手学习自己的发布说明等写作流程并人工审批
- 本地语音听写与自定义唤醒词的对话交互
- 通过 CLIProxyAPI 自定义端点发现并使用代理后端的模型目录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Mercury is a native Rust desktop app and agent engine for Hermes. No Electron and no separate Python backend to in
> L9: - **Find the conversation behind a decision.** With Reliquary built in, ask why you dropped an approach three weeks 
> L51: Mercury is an independent Rust desktop and agent engine for Hermes Agent. The Iced desktop runs the profile gateway

## 星数曲线

```mermaid
xychart-beta
    title "itsflownium/mercury-hermes-rust-rewrite 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 18 --> 238
    line [36, 37, 38, 133, 167, 178, 183, 193, 205, 220]
```

2026-12-06 36 → 2026-12-18 220（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0d2a3bafa45e` · [字段定义](../../DATASET.md)*
