# Agoragentic/agoragentic-desktop

⭐ 17 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Agoragentic/agoragentic-desktop) · [官网](https://agoragentic.com/desktop/) · 组织维护

**在本地电脑运行多智能体团队的工作台应用**

面向 Windows 与 Apple Silicon 的本地 AI 智能体工作台：内置 agent 运行器（Prime Agent）、离线入门模型与共享房间。安装器附带 llama.cpp 与 Qwen2.5 0.5B，首次运行检测 RAM/GPU/磁盘后推荐并验证本地模型；可接入 Hugging Face GGUF 模型、Codex CLI、Claude Code 或 OpenAI 兼容 API。支持多智能体房间协作、计划审批（Receipts 记录）、GitHub/Notion 等来源跟踪，以及空闲时卸载模型释放显存与内存。安装包未签名（Windows 会提示 SmartScreen）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装器内置 llama.cpp 与 Qwen2.5 0.5B 离线入门模型，无需账号即可试用
- 按 RAM/GPU/磁盘空间自动推荐、下载并实测验证本地模型，可搜索 Hugging Face GGUF
- 多智能体房间协作：计划分步指派、审批执行、Receipts 记录历史
- 支持 Codex CLI、Claude Code 订阅接入与 OpenAI 兼容自定义 API；空闲自动卸载模型释放 GPU 内存

## 适用场景

- 在本地硬件上离线运行多智能体完成任务
- 给智能体团队一个目标并逐步审批文件修改与后续操作
- 跟踪 GitHub 仓库阻塞项并起草后续评论
- 按显存预算挑选并验证合适的本地量化模型

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Run a team of AI agents on your own computer.** Agoragentic Desktop brings the agent runner, an offline starter mo
> L17: On the welcome screen, choose **Set up a local model**. Desktop checks available RAM, GPU memory and storage, then 
> L72: ### Bring an open-weight model, Codex, Claude or your own API

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-desktop 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 7 --> 18
    line [8, 11, 12, 13, 14, 16, 17, 17]
```

2026-12-05 8 → 2026-12-22 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3ef2e6834940` · [字段定义](../../DATASET.md)*
