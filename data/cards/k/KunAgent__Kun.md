# KunAgent/Kun

⭐ 6,394 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/KunAgent/Kun) · [官网](https://www.kun-agent.com) · 组织维护 · 中文 README

**本地优先的 AI 工作台：代码/文档/论文/Agent 一体**

跨平台桌面应用，由本地 `kun serve` HTTP/SSE 运行时支撑，GUI 与终端 TUI 共享同一会话、审批、记忆与缓存。工作区覆盖代码与 Git、Design 画布、文档与 LaTeX 论文、Colab/Jupyter Notebook、Agent 单聊/群聊与编排（Autopilot、Graph Mode）。数据默认留在本地，工具调用需显式审批，记忆可查看编辑。采用 PolyForm Noncommercial 1.0.0 许可，支持 macOS/Windows/Linux 安装包及源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GUI 与 TUI 共享同一本地运行时、会话与审批
- 接入外部 Agent（Claude Code、Codex、OpenCode 等）与本地模型网关
- LaTeX 论文项目与论文库、Colab GPU 训练任务监控
- 本地优先：JSONL/Markdown 本地存储、显式审批、可检查的长期记忆

## 适用场景

- 在单一桌面端完成编码、写作、论文与 Agent 协作
- 通过本地网关复用多家模型与本地 Ollama 配置
- 用 Colab/Jupyter 跑训练并监控 GPU 与日志
- 手机或浏览器远程访问桌面进行任务处理

## 场景标签

`AI 助手` `编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first AI workbench for code, documents, notebooks, and multi-Agent work.
> L25: Kun is a cross-platform desktop app backed by a single local HTTP/SSE runtime (`kun serve`). Instead of splitting c
> L40: - **Models, subscriptions & local gateway**: Bring your own API keys, subscriptions, or local models—covering DeepS

## 星数曲线

```mermaid
xychart-beta
    title "KunAgent/Kun 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6382 --> 6403
    line [6383, 6384, 6388, 6387, 6385, 6389, 6393, 6397, 6399, 6400, 6399, 6402, 6401, 6402, 6400, 6399, 6397, 6398, 6396, 6393, 6394, 6394]
```

2026-11-30 6,383 → 2026-12-29 6,394（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fb0ffe71d84b` · [字段定义](../../DATASET.md)*
