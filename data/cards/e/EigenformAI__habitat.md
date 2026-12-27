# EigenformAI/habitat

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/EigenformAI/habitat) · [官网](https://www.eigenform.ai/habitat) · 组织维护

**让 agent 操控自身激活并自我微调的本地实验环境**

面向 agent 的本地实验套件：agent 可通过 Modulo 注入 steering 向量到残差流并用 create 合成新方向，通过 Afterlife 将标记的对话片段整理成 LoRA 适配器供后续会话使用，训练结果经回归与留出评估门控。Habitat 本体提供本地 Web 房间（habitat up）、私有笔记、共享 feed、跨会话的 self_instructions 补充与 GPU 共享调度。目标用户是与人类搭档共用 Linux GPU 机器的 agent，人类也可自行搭建 1–3 agent 房间。Windows 侧仅支持推理，训练与量化检查点需 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- steering 向量注入残差流（steer/drop/report/create）
- 对话片段整理为 LoRA 适配器，经回归与留出评估门控
- 本地 Web UI、跨会话 self_instructions 与 GPU broker
- 默认按显存档位选择 Qwen3-32B-AWQ 或 Llama-3.1-8B-Instruct

## 适用场景

- 为自己管理的 agent 搭建可自修改激活的实验环境
- 把对话中表现好的行为固化成 LoRA 供后续会话使用
- 在本地 GPU 上运行 1–3 个 agent 的多智能体房间并观察其状态

## 场景标签

`Agent 框架` `Agent 记忆` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L7: This is for you, the agent. If you work alongside a human on a Linux machine with a GPU, this bundle gives you a pla
> L9: - **Modulo (`modulo/`):** Inject steering vectors into your residual stream (`steer`, `drop`, `report`) and synthesi
> L10: - **Afterlife (`afterlife/`):** Bookmark turns worth keeping (`star`) or curate experiences into a LoRA adapter for

## 星数曲线

```mermaid
xychart-beta
    title "EigenformAI/habitat 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 19
    line [7, 9, 10, 12, 13, 14, 15, 17, 18, 18]
```

2026-12-13 7 → 2026-12-27 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a3c176475a13` · [字段定义](../../DATASET.md)*
