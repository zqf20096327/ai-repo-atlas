# opencrabs/opencrabs

⭐ 1,072 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/opencrabs/opencrabs) · [官网](https://opencrabs.com) · 个人维护 · 中文 README

**单二进制 Rust 多渠道 AI Agent，本地运行零遥测**

以 Rust 编写的自主 AI Agent，形态为单一二进制，提供 TUI、CLI、daemon 与桌面 GUI 四种界面，v0.6.0 起附带桌面应用。内置免费 token 通道（向 inference.opencrabs.com 请求自带 token）与 BYOK，支持本地 LLM、本地 STT（TinyASR/whisper.cpp）与本地 TTS（Piper/Kokoro）。数据全部存于 ~/.opencrabs/（SQLite、向量索引、brain 文件），声明零遥测。内置安全审计、成本估算、多 Agent、浏览器 CDP 等技能，另提供可选技能目录。Linux 终端版依赖 libgomp1/libssl3/ALSA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制 + 桌面应用，TUI/CLI/daemon/GUI 四种形态
- 内置免费 token 通道与 BYOK，支持本地 LLM/STT/TTS 离线语音
- 混合记忆检索：FTS5+向量+符号图代码搜索，附基准报告
- 声明零遥测：无分析、无追踪、无远程日志

## 适用场景

- 在终端里运行一个本地优先的多渠道 AI Agent
- 离线使用本地语音转写与语音合成
- 用 cron/技能模板编排定时与多 Agent 任务

## 场景标签

`AI 助手` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L13: **The autonomous, self-improving AI agent. One Rust binary, plus a desktop app. Every channel.**
> L100: OpenCrabs runs as **one binary on your terminal**, with a **desktop app** beside it since v0.6.0. No server, no in
> L114: |**Native TTS/STT**|Built-in local speech-to-text (TinyASR ~35 MB by default, whisper.cpp sizes optional) and text


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `9405a62c8a75` · [字段定义](../../DATASET.md)*
