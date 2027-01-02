# dokyit/Trek

⭐ 39 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 组织维护

**单收件箱并行运行多个编码 Agent 的开源桌面应用**

Trek ADE 是一款 Rust + GPUI 编写的原生桌面应用，把 Claude Code、Codex、OpenCode、Grok Build、Copilot 及任何 ACP 兼容 Agent 集中在一个收件箱并行运行，每个线程可用独立 git worktree。线程停在需审批处等待用户放行，支持按回合查看/撤销改动、PR 卡片、内置终端/浏览器/iOS 模拟器，并配 iPhone/iPad 伴侣应用与 Android 浏览器远程。自述为 Conductor 的开源替代，提供 macOS/Windows 安装包与 Linux AppImage/.deb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个收件箱并行运行多个 CLI 编码 Agent，支持每线程独立 git worktree
- 停等审批的线程模型与四档放行级别、Plan 模式
- 接入 API 与本地模型（Ollama、LM Studio、llama.cpp MLX 及任意 OpenAI 兼容端点）
- iPhone/iPad 伴侣应用与 Android 浏览器远程，经 TLS 配对连接本机

## 适用场景

- 在 Mac/Windows/Linux 上同时跑多个 Claude Code、Codex 任务
- 出差时用 iPhone 审批 Agent 的计划与提问
- 让 Codex 评审 Claude 的方案，多 Agent 互查
- 通过 Ollama 等本地模型在相同审批流程下运行 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  Trek ADE is a free native desktop app that runs your coding agents from one inbox: Claude Code, Codex, OpenCode, G
> L141: ## Works with
> L176:  Any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 40
    line [29, 31, 32, 34, 35, 36, 38, 39, 39]
```

2026-12-04 29 → 2027-01-02 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `da8c7108d2c2` · [字段定义](../../DATASET.md)*
