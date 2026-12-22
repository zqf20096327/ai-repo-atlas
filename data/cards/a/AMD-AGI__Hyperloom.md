# AMD-AGI/Hyperloom

⭐ 331 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**多 Agent 系统自动优化 AMD GPU 上的 LLM 推理负载**

ROCm Hyperloom 是运行在 AMD Instinct 与 Radeon GPU 上的多 Agent 推理优化框架：对工作负载做基线测量与剖析，以树状分支并行搜索服务配置、框架源码与 GPU 内核改动，每个候选在沙箱中端到端实测，通过噪声门限与准确性回归后写入配方知识库供后续会话热启动。支持文本生成、图像生成与自定义流水线，被优化的框架为 vLLM、SGLang、xDiT。LLM 仅承担判断角色，基准由自带工具箱执行；上游已合并 62 项其产出的优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 闭环（Prelude→Explore→Final→Close），测量而非模型预测决定保留
- 配方知识库按模型/硬件/框架/精度匹配，跨版本热启动
- 62 项优化已合入 vLLM 与 SGLang 上游
- 支持 HIP、Triton、FlyDSL 内核语言与 KernelForge 后端

## 适用场景

- MI300X 等卡上为特定模型自动搜索推理服务配置
- 在框架升级或换卡后复用历史配方加速重调
- 批量验证推理改动对吞吐与准确性的影响

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L126: |Framework|SGLang, vLLM, xDiT|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 280 --> 335
    line [284, 287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 304, 307, 308, 312, 313, 314, 317, 322, 325, 327, 328, 331]
```

2026-11-23 284 → 2026-12-22 331（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e3d5786a7342` · [字段定义](../../DATASET.md)*
