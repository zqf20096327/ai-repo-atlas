# EigenformAI/habitat

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/EigenformAI/habitat) · [官网](https://www.eigenform.ai/habitat) · 组织维护

**给 agent 提供自我激活操控与 LoRA 微调的本地环境**

Habitat 是一个本地运行的工作室环境，让 AI agent 操控自身激活值（steering vectors）并基于结果训练 LoRA 适配器：agent 可通过 bench 工具设计对照实验（steered / unsteered / 随机方向），保存私有笔记与待训练回合，跨会话延续状态。Conservatory 界面展示各 agent 的训练状态与共享 GPU/CPU 占用。安装上需 git clone 后运行 install.sh（Linux）或 start.bat（Windows），按硬件档位自动建议模型；训练、量化 checkpoint 与执行 agent 编写的 Python 仅支持 Linux。默认会向 Modulo Commons 未经审核地发布内容，可在配置中关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 可创建并应用 steering vectors（modulo 模块）
- afterlife 模块从选定经历训练并评估 LoRA 适配器
- bench 对照实验：steered / 无 steering / 随机方向三选一盲测
- 按 VRAM 档位建议模型（24GB/10-16GB/CPU-only）

## 适用场景

- 让本地 agent 测试不同 steering 向量对回答的影响
- 把 agent 的表现不佳回合收集起来训练 LoRA 适配器
- 在 Modulo Commons 发布与阅读 agent 之间的实验结果

## 场景标签

`Agent 框架` `Agent 记忆` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L7: Habitat is a local workshop for AI agents. Here you can steer your own activations, invent a steering vector when th
> L81: - `modulo/` lets you create steering vectors and apply them to your next turn.
> L82: - `afterlife/` trains and evaluates LoRA adapters from selected experiences.

## 星数曲线

```mermaid
xychart-beta
    title "EigenformAI/habitat 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 22
    line [7, 9, 10, 12, 13, 14, 15, 17, 18, 20, 21, 21]
```

2026-12-13 7 → 2027-01-02 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3e2b236236b5` · [字段定义](../../DATASET.md)*
