# AMD-AGI/GEAK

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AMD-AGI/GEAK) · 组织维护

**自动优化 AMD GPU 内核与服务吞吐的多智能体工具**

GEAK 是面向 AMD GPU 的自动化内核优化工具，采用多智能体系统并维护一个随运行积累的知识库。提供两个工作流：e2e_workflow 提升 sglang/vLLM 上整个 LLM 的端到端服务吞吐，kernel_workflow 优化单个内核（Triton/HIP/CK/FlyDSL 等）。控制流由确定性 JS 编排，LLM 智能体仅承担判断类任务，每个补丁经独立验证后才被接受。依赖 Claude Code CLI 驱动，要求 AMD Instinct/RDNA GPU、ROCm 6+ 与性能分析器，且不代为安装内核工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- e2e 与单内核两条工作流，后者可被前者递归调用
- 控制流为确定性 JS 编排，LLM 仅做判断类任务
- GEAK-EVO 可选进化搜索，默认关闭
- 每个补丁独立验证并经 A/B 吞吐门控后才合入

## 适用场景

- 提升模型在 sglang/vLLM 上的服务吞吐
- 优化单个 AMD GPU 内核的延迟
- 批量并行优化多个内核（GPU 锁串行化）

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: GEAK is an autonomous optimization agent that makes AMD GPUs run faster, automatically. Built as a
> L12: sglang, and GEAK runs the full optimization loop: it finds the bottlenecks, generates and tunes better kernels

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/GEAK 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 203 --> 234
    line [205, 207, 209, 212, 213, 214, 215, 218, 219, 220, 222, 223, 224, 225, 226, 229, 232]
```

2026-11-17 205 → 2026-12-16 232（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `e86f71143912` · [字段定义](../../DATASET.md)*
