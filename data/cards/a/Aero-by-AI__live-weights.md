# Aero-by-AI/live-weights

⭐ 163 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Aero-by-AI/live-weights) · 个人维护 · 中文 README

**运行中本地 LLM 的实时权重编辑器与自检面板**

面向在本地引擎上已加载运行的 GGUF 模型：提供权重实时查看与编辑（不重载、不训练、不改磁盘文件）、层间断点调试、脉冲式最小编辑搜索、激活路径可视化、专家剪枝与 Agent 沙箱（模型作为 agent 研究并编辑自身权重）等功能，以标签页面板组织。依赖 Linux、root 权限与 Gufo 引擎，当前仅在 Qwen4-35B-A3B 单机单模型上验证；编辑写入另一进程内存，写坏可致模型异常。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行中模型权重实时编辑，可撤销且不改磁盘文件
- 外挂式层断点调试器：停在任意层读写状态、单步继续
- Pulse 标签扫描各层寻找最小编辑并带随机对照验证
- Agent 沙箱：模型在无网络、无文件访问下自编辑权重

## 适用场景

- 对运行中的本地模型即时试验某条权重的修改效果
- 逐层观察一个词在模型内部的激活路径
- 研究主题引导方向、离群值扫描与专家剪枝

## 场景标签

 · 领域:LLM 基础设施/可解释性与调试

## 证据(README 行号)

> L13: **live-weights** lets you change the weights of a local LLM while it is running. Ask a question, change a number, a
> L134: You need Linux, root, Python 3 and a GGUF model already running on **Gufo**, the engine this was developed on. The

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 131
    line [6, 9, 12, 120]
```

2026-12-24 6 → 2026-12-27 120（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `61f429632e73` · [字段定义](../../DATASET.md)*
