# maziluiosif/oxi

⭐ 37 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/maziluiosif/oxi) · [官网](https://maziluiosif.github.io/oxi/) · 个人维护

**多编码代理统一桌面客户端：一个会话中切换 Claude Code、Codex 等代理**

Rust 编写的原生桌面应用（eframe/egui），把 Claude Code、Codex、Cursor、GitHub Copilot 等编码代理接入同一工作区，支持会话中途切换代理并保留上下文。机制上：Claude Code/Codex 走原生 CLI 登录，其余通过 ACP 协议接入；Orchestrator 模式将任务拆分给并行 worker，在隔离 git worktree 中编辑并合并回未提交变更；Router 按轮次选模型并在配额耗尽时故障转移；本地模型通过自动安装的 llama-server 运行 GGUF。单二进制约 70 MB 内存，提供安装脚本、Homebrew 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话中途切换代理且上下文随行（原生 CLI + ACP 协议）
- Orchestrator 多代理并行编排，隔离 git worktree 与配额感知重路由
- 本地 GGUF 模型：自动安装 llama-server，兼容 LM Studio/Ollama/llama.cpp
- 单 Rust 二进制，无 Electron，约 70 MB 内存，MIT 许可

## 适用场景

- 在多个编码代理订阅间复用配额而不丢失对话上下文
- 把大任务拆给多个代理并行开发并审查合并结果
- 本地运行开源模型处理代码任务保持数据隐私

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, OpenCode, and Muse Code in one workspace.
> L4:  Switch agents mid-chat with full context, run multi-agent Orchestrator teams in parallel worktrees, or run local op
> L105:  Any provider, or all of them. Claude Code and Codex run directly on their native CLIs; Antigravity (<code>agy acp

## 星数曲线

```mermaid
xychart-beta
    title "maziluiosif/oxi 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-07", "2026-12-10"]
    y-axis "stars" 29 --> 38
    line [30, 31, 32, 33, 34, 35, 34, 36, 37, 37]
```

2026-11-11 30 → 2026-12-10 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dfd5e78610f8` · [字段定义](../../DATASET.md)*
