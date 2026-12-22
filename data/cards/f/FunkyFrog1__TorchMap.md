# FunkyFrog1/TorchMap

⭐ 10 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/FunkyFrog1/TorchMap) · 个人维护 · 中文 README

**本地模型谱系与训练曲线看板，供开发者追踪模型版本**

本地运行的模型管理看板：为每个模型版本生成卡片，用连接线记录版本间的派生关系，支持按日期或代际分组的路线图布局与祖先追溯；双击卡片可对比其与父版本的训练曲线，评估结果绑定具体 checkpoint、数据集、split、协议与权重变体。附带只读 MCP server，供 Codex/Cursor/VS Code 等 agent 查询模型卡、谱系与 checkpoint 分数；通过目录服务器或 CLI 接入已有训练与评估脚本的指标与权重。需 Node.js 22+，绑定 loopback，共享访问需 SSH 隧道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型版本卡片与谱系连接，按日期或代际分组展示
- 训练曲线与父版本对比，checkpoint 结果绑定数据集/split/权重变体
- 只读 MCP server 供 AI agent 查询模型卡与谱系
- 框架无关的事件协议，通过 CLI 或目录模式接入现有训练脚本

## 适用场景

- 记录微调、消融实验与 baseline 的派生关系
- 对比不同分支训练曲线与各 checkpoint 测试分数
- 让 AI agent 查询模型版本来源与评估结果

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: **Manage your models on a map.**
> L51: The local, read-only MCP server lets an agent find model cards, trace their lineage to an exact starting checkpoint
> L86: The protocol is framework-independent and retains the `tensormap/…` identifiers and `TENSORMAP_*` environment varia

## 星数曲线

```mermaid
xychart-beta
    title "FunkyFrog1/TorchMap 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-22"]
    y-axis "stars" 5 --> 11
    line [6, 8, 9, 10, 10]
```

2026-12-03 6 → 2026-12-22 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4cf940ec5224` · [字段定义](../../DATASET.md)*
