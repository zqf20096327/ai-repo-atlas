# jaylfc/taosmd

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI agent 长期记忆系统（8GB RAM 即可）**

面向 AI agent 的本地优先记忆层：所有对话原文先进入不可覆盖的 append-only 存档，其上派生知识图谱与混合检索（关键词+向量），并内置校验器核对每条抽取事实是否被原文支持，不支持的事实不进入召回。安装脚本按检测到的硬件自动选择模型（ONNX 嵌入模型、Qwen3-4B 或 RK3588 NPU 版），支持 pip、源码及 agent 代装路径，提供 MCP 服务器选项。README 报告 LongMemEval-S 检索 Recall@5 为 97.0%，并披露端到端 Judge 指标曾因评分解析 bug 被高估、修复后为 43–61%（视配置）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零丢失 verbatim 存档 + 事实-原文校验器，不支持的事实被排除在召回外
- 混合检索（关键词+向量融合）与知识图谱
- 安装脚本按硬件自动配置：8GB RAM 起步，NPU/GPU 可选，RK3588 走 RKLLM NPU 模型
- 框架无关，提供 agent 规则块与多 agent 隔离机制

## 适用场景

- 让本地运行的 coding agent 拥有可审计的长期记忆
- 离线/隔离环境下为 agent 提供对话记忆
- 在树莓派/迷你主机等低配设备上运行记忆层

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L51: The agent will pull the repo, run the install, register itself, append the per-turn rules block to its own instruct
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-13", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-02 86 → 2026-12-31 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `583f8cd6be20` · [字段定义](../../DATASET.md)*
