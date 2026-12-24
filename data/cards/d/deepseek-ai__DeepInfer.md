# deepseek-ai/DeepInfer

⭐ 28,215 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/deepseek-ai/DeepInfer) · 组织维护

**为 DeepSeek 模型提供大规模生产级离线推理的框架**

DeepSeek 团队开源的推理框架，支撑其大规模生产服务，当前发布版提供离线推理能力，支持 DeepSeek-V4.1-Flash。核心机制包括优化内核（FlashMLA/DeepGEMM/DeepEP 等）、Attention DP 与 MoE EP 并行、置信度调度验证、异步调度、批量不变推理与确定性采样、正则/JSON schema/EBNF 结构化输出。完整推理服务还需外接 KV cache 系统与 PD 分离等组件，本版未包含。仅支持 Linux，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 优化内核与异步零开销批量调度器
- 批量不变推理与确定性采样（固定 seq_seed）
- 结构化输出支持 regex/JSON schema/EBNF 约束
- 支持 NVIDIA SM100 GPU 与华为昇腾 950 NPU

## 适用场景

- 对 DeepSeek-V4.1-Flash 做大规模离线批量推理
- 需要批量不变或确定性采样输出的推理任务
- 在昇腾 950 NPU 上部署 DeepSeek 模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: DeepInfer is the high-performance inference framework that powers DeepSeek's large-scale production services. This o
> L11: - Optimized kernels, model and sampler runtime

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/DeepInfer 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26156 --> 28402
    line [26343, 26378, 26398, 26411, 26430, 26445, 26473, 27366, 27645, 27763, 27812, 27830, 27889, 27964, 27981, 27996, 28014, 28030, 28066, 28095, 28127, 28150, 28157, 28173, 28188, 28204, 28215]
```

2026-11-25 26,343 → 2026-12-24 28,215（+1,872）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `d4e9e7452cfd` · [字段定义](../../DATASET.md)*
