# John-Varghese-EH/Vant

⭐ 114 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/John-Varghese-EH/Vant) · 个人维护

**把工作站 GPU 通过加密 P2P 隧道共享给笔记本开发环境**

Rust 编写的工具，将工作站 GPU 通过 iroh QUIC 端到端加密隧道暴露给轻量笔记本，无需端口转发或 VPN。提供 CLI 与 Tauri v2 桌面应用，主机端运行为 vantd 守护进程，支持作用域邀请（模型白名单、TTL、并发上限）、Claude Code 等编码代理的本地回环环境配置与还原、P2P 与本地回环基准测试脚本。可编排 Ollama、ComfyUI 等 16+ AI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iroh QUIC P2P 加密隧道，无需端口转发或 VPN
- 作用域邀请机制：模型白名单、TTL、并发上限
- 编码代理（Claude Code/Codex CLI/Cursor/OpenCode）环境一键配置与还原
- 编排 Ollama、ComfyUI 等 16+ AI 工具

## 适用场景

- 把高性能游戏 PC 的 GPU 借给笔记本跑本地模型
- 让 Claude Code/Cursor 通过本地代理使用远程 GPU
- 向朋友限时共享 GPU 而不开放整个机器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  Zero-VPN, Scoped Remote GPU Sharing and Coding-Agent Gateway
> L10:  No port forwarding, no VPN, and scoped local loopback compatibility for Claude Code, Codex CLI, Cursor, and OpenCo

## 星数曲线

```mermaid
xychart-beta
    title "John-Varghese-EH/Vant 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 50 --> 119
    line [55, 58, 60, 62, 66, 67, 72, 74, 75, 77, 78, 75, 77, 79, 84, 88, 91, 92, 94, 96, 105, 112, 114, 114]
```

2026-12-01 55 → 2026-12-30 114（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ac172f8f8877` · [字段定义](../../DATASET.md)*
