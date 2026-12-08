# deepseek-ai/DeepInfer

⭐ 27,830 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/deepseek-ai/DeepInfer) · 组织维护 · 中文 README

**面向 DeepSeek 模型的大规模离线推理框架**

DeepSeek 官方开源的推理框架，为其生产服务提供离线推理能力。支持 DeepSeek-V4.1-Flash 模型，提供优化内核（FlashMLA、DeepGEMM、DeepEP 等）、Attention DP/CP、MoE EP+EPLB 并行、异步批调度、批不变推理、确定性采样、结构化输出等特性。硬件支持 NVIDIA SM100 GPU 与华为 Ascend 950 NPU。需从源码构建；完整推理服务还需 KV cache 系统与 PD 分离等外部组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 DeepSeek-V4.1-Flash 离线推理
- 优化内核与 MoE EP+EPLB 并行、异步零开销批调度
- 批不变推理与确定性采样（环境变量控制）
- 结构化输出：正则/JSON Schema/EBNF 约束生成

## 适用场景

- 在自己的 SM100 GPU 或 Ascend 950 NPU 集群上离线运行 DeepSeek-V4.1-Flash
- 需要可复现的确定性采样与批不变推理
- 用 JSON Schema 或正则约束生成输出

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: DeepInfer is the high-performance inference framework that powers DeepSeek's large-scale production services. This o
> L30: Supported hardware:

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/DeepInfer 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 25443 --> 28047
    line [25660, 25807, 25861, 25903, 25962, 26024, 26071, 26114, 26164, 26204, 26235, 26259, 26295, 26320, 26343, 26378, 26398, 26411, 26430, 26445, 26473, 27366, 27645, 27763, 27812, 27830, 27830]
```

2026-11-08 25,660 → 2026-12-08 27,830（+2,170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a5b5b22a6047` · [字段定义](../../DATASET.md)*
