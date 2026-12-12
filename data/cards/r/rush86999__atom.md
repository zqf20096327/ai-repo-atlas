# rush86999/atom

⭐ 914 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/rush86999/atom) · [官网](https://github.com/rush86999/atom/blob/main/docs/getting_started/quick-start.md) · 个人维护

**自托管业务流程 AI agent 工作区：教规则、审来源、人审批**

面向运营团队与开发者的开源自托管工作区：将业务规则、字段映射、修正记录保存为可复用课程，agent 运行时读取这些课程执行报价、工作簿、文档等任务，产出可检查的来源、计算与交付物，并通过权限、策略与人工检查点控制哪些动作需审批。本地示例无需生成式模型与 API key，读取本地 CSV 按规则生成 Word 文档；可通过 Settings 接入云端模型或本地 OpenAI 兼容端点（含 Ollama）。部署为单租户，AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 教-审-批机制：规则保存为课程，修正可复用于后续任务
- 本地示例无需生成式模型、API key 或联网账号
- 权限、策略与人工检查点控制 agent 动作
- 支持本地 OpenAI 兼容端点与 Ollama 运行

## 适用场景

- 让 agent 按 taught 规则准备销售报价并人工复核结果
- 缺失信息到达后恢复并继续挂起的任务
- 为团队重复性流程搭建小型 Canvas mini-app 工具

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Atom — Self-hosted AI agents for business workflows
> L5: Atom is an open-source workspace for operations teams and developers automating
> L17: **Get a completed quote without a generative AI model, API key, or connected

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 911 --> 916
    line [914, 915, 914, 913, 912, 913, 914, 914]
```

2026-11-13 914 → 2026-12-12 914（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `16c81785a29c` · [字段定义](../../DATASET.md)*
