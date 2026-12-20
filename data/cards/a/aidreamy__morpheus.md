# aidreamy/morpheus

⭐ 20 · Rust · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/aidreamy/morpheus) · [官网](https://morpheus.aidreamy.com) · 个人维护

**终端内多 agent 编排工作区，统一运行多个编码 agent**

用 Rust 与 Ratatui 从零构建的终端 agent 工作区：在同一个 TUI 的分屏面板中运行多个外部 agent（Claude、Gemini、Codex、Cline 等），每个 agent 保持独立会话、模型与可选 git worktree，由主 agent 协调任务分发与结果汇总。通过辅助功能树读取并操作图形界面，仅在必要时回退到截图以减少图像与 token 消耗；提供者、模型与运行模式直接在界面内配置。架构拆分为开发工具、TUI 组件、SDK 与记忆召回等独立 crate，可脱离应用复用。支持 Linux 与 Windows（macOS 未测试），另提供本地 RAG 与语音输出变体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同界面分屏运行多个外部 agent，主 agent 协调任务分发
- 通过辅助功能树驱动图形界面，减少截图与 token 消耗
- 模块化 crate：工具、TUI 组件、SDK、记忆召回独立复用
- 本地语音输出变体（Kokoro，含巴西葡萄牙语支持）

## 适用场景

- 在多个编码 agent 之间切换与组合，避免绑定单一生态
- 同时推进多个小任务时在现有 agent 之上叠加管理层
- 让 agent 操作图形应用界面

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Morpheus is not meant to replace established coding agents. It is designed to work alongside them as an orchestrati
> L13: - **Multi-agent collaboration**: run different state-of-the-art agents (Claude, Gemini, Codex, Cline, etc.) in the 

## 星数曲线

```mermaid
xychart-beta
    title "aidreamy/morpheus 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-20"]
    y-axis "stars" 14 --> 21
    line [15, 16, 18, 20, 20]
```

2026-11-21 15 → 2026-12-20 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `91c17dc60d05` · [字段定义](../../DATASET.md)*
