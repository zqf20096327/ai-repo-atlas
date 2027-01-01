# Agoragentic/agoragentic-desktop

⭐ 19 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Agoragentic/agoragentic-desktop) · [官网](https://agoragentic.com/desktop/) · 组织维护

**Windows/macOS 本地 AI agent 工作区：离线模型跑 agent 团队**

Electron 桌面应用，在本地运行一组 AI agent：内置离线起步模型 Liquid Fusion VL 2B（低内存回退 Qwen2.5 0.5B），本地推理基于 llama.cpp 运行时，支持 MCP 工具与仓库/网页来源，每次文件变更生成可审批的 receipt。安装方式为 Windows x64 安装包与 Apple Silicon 磁盘镜像（macOS 13.3+），也可从源码构建。可接入外部 provider（Codex CLI、Claude、自有 API、Hugging Face GGUF 模型或本地模型服务器）。内置 Liquid 模型采用 LFM Open License，年营收超过 1000 万美元时商用需审阅该许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Liquid Fusion VL 2B 离线模型与 Qwen2.5 0.5B 低内存回退
- 每次变更生成 receipt，文件改动与后续动作可审批
- 支持 Hugging Face GGUF 模型下载与 Vulkan/CPU/Metal 推理
- 可选接入 Codex CLI、Claude、自有 API 或自建模型服务器

## 适用场景

- 在本地无联网账号的情况下运行 agent 团队完成目标
- 逐项审查并批准 agent 对文件的修改
- 定时检查 GitHub 仓库变化并在对话中接收更新

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Run a team of AI agents on your own computer.** Agoragentic Desktop brings the agent runner, an offline starter mo
> L60: Quick setup checks available RAM, usable GPU memory and free disk space. Its recommendation is the largest model in

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-desktop 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7 --> 20
    line [8, 11, 12, 13, 14, 16, 17, 18, 19, 19]
```

2026-12-05 8 → 2027-01-01 19（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5d4980ac24a0` · [字段定义](../../DATASET.md)*
