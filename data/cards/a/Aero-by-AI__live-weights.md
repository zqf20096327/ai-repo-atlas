# Aero-by-AI/live-weights

⭐ 120 · Python · 推送 2026-12-26 · [GitHub](https://github.com/Aero-by-AI/live-weights) · 个人维护

**给运行中的本地 LLM 实时读写权重的编辑器与自编辑实验台**

工具定位为 GGUF 格式模型的运行时权重编辑器：在模型保持加载并继续回答的同时，定位 GPU 内存中的每个张量并读取/改写数值，磁盘文件不变且支持一键还原。其上叠加一个自编辑实验框架：模型作为无网络无文件沙箱中的 agent，提出编辑前须给出数值预测，由普通代码编写的 judge 按预设规则判定是否改进。作者声明状态为 experimental，且尚无编辑通过密封确认测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行中模型张量的实时读取/改写/还原，含量化格式回写与偏差报告
- 模型作为沙箱 agent 自编辑权重，代码 judge 而非模型自评
- 专家路由可视化、答案交换、逐步剪枝与行为地图等测量面板
- 另有 stdio MCP 服务器向沙箱外 agent 提供只读与测量工具

## 适用场景

- 秒级验证某个张量/专家对特定问题答案的影响
- 向已加载模型注入已知退化来测试服务自身的健康检查
- 动手演示量化（Q4_K 等）回写如何抹除编辑
- 搭建递归自我改进实验的测试台

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **live-weights** opens a local LLM that is already running, finds every tensor in GPU memory and lets you read and r
> L11: On top of the editor there is a harness that lets the model study and edit its own weights, with a judge written in
> L69: 1. The model is already running. A small server finds its process and maps every tensor of the GGUF file to where i

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 13
    line [6, 9, 12]
```

2026-12-24 6 → 2026-12-26 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2808b5108f75` · [字段定义](../../DATASET.md)*
