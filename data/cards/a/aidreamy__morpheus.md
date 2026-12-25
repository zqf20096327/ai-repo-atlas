# aidreamy/morpheus

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/aidreamy/morpheus) · [官网](https://morpheus.aidreamy.com) · 个人维护

**终端多智能体编排器：统一界面运行多个编码 Agent**

用 Rust 与 Ratatui 构建的终端 Agent 工作区：在分屏中同时运行多个外部 Agent（每个保留独立会话、模型与可选 git worktree），主 Agent 负责任务分发与结果汇总；通过辅助功能树读取并操作图形界面，必要时回退到截图方式以减少 token 消耗；Provider、模型与模式在 TUI 内直接配置。以下载脚本安装，提供 slim/slim-embed/slim-speak 三种变体（本地 RAG、Kokoro 语音），/issues 面板标注为原型且存在可被操纵的安全限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 分屏：同时运行多个外部 Agent，各保持独立会话与可选 git worktree
- 基于辅助功能树的 computer tools，减少截图与 token 消耗
- Ratatui 从零构建的 TUI，Provider/模型/模式在界面内配置
- 模块化 crates：开发工具、TUI 组件、SDK 与记忆召回可独立复用

## 适用场景

- 在同一终端界面并排运行多个编码 Agent 协作完成任务
- 让 Agent 通过辅助功能树操作图形应用
- 在多个并行小任务上叠加编排层而不更换现有 Agent 工具链

## 场景标签

`多智能体` `编码 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: Morpheus is not meant to replace established coding agents. It is designed to work alongside them as an orchestrati
> L13: - **Multi-agent collaboration**: run different state-of-the-art agents (Claude, Gemini, Codex, Cline, etc.) in the 
> L32: - **Multi-agent mode (`/agents`)**: run external agents (Gemini, Claude, Codex, Cline, and others) alongside the ma

## 星数曲线

```mermaid
xychart-beta
    title "aidreamy/morpheus 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f43e53cfd312` · [字段定义](../../DATASET.md)*
