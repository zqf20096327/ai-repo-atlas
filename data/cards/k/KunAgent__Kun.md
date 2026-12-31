# KunAgent/Kun

⭐ 6,392 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/KunAgent/Kun) · [官网](https://www.kun-agent.com) · 组织维护 · 中文 README

**本地优先的多 Agent 工作台：编码/写作/设计/研究一站式**

Kun 是一个本地优先的桌面 AI 工作台，整合 Code（项目、终端、Git 与 diff 审查）、Design & 3D（原型画布与 3D 模型预览）、Work（文档、论文、LaTeX、表格）、Notebooks（Colab/Jupyter 训练管理）与 Agent 聊天编排等模块。桌面 GUI 与终端 TUI 共享本地 HTTP/SSE 运行时 `kun serve`，会话、审批与模型设置在两者间同步。模型接入支持 API key、订阅或本地服务，内置本地模型网关可复用同一套 provider 配置。采用 PolyForm Noncommercial 1.0.0 许可。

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

- 桌面 GUI 与终端 TUI 共享同一 `kun serve` 本地运行时
- 接入内置 Agent 与外部引擎（Claude Code、Codex、OpenCode 等 ACP/CLI）
- 内置本地模型网关，provider 配置可被其他工具复用
- 工具调用、工作区、远程桌面均需显式审批，数据留本地

## 适用场景

- 在一个工作台里完成编码、文档撰写与原型设计
- 用 /swarm 并行执行多个任务并汇总结果
- 管理 Colab/Jupyter 训练任务并监控 GPU 指标
- 通过本地网关统一管理多个模型 provider 配置

## 场景标签

`模型网关` `多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first AI workbench for coding, design, documents, and notebooks with multiple Agents.
> L40:  Agent chats: one-on-one or group chats with personal Agents, Codex, Claude Code and OpenCode
> L50: - **Models, subscriptions & local gateway**: Bring API keys, subscriptions, or local models—DeepSeek (including nat

## 星数曲线

```mermaid
xychart-beta
    title "KunAgent/Kun 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6383 --> 6403
    line [6384, 6388, 6387, 6385, 6389, 6393, 6397, 6399, 6400, 6399, 6402, 6401, 6402, 6400, 6399, 6397, 6398, 6396, 6393, 6394, 6392, 6392]
```

2026-12-02 6,384 → 2026-12-31 6,392（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `25dc0cbedbcc` · [字段定义](../../DATASET.md)*
