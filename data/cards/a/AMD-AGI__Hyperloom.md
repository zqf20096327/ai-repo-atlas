# AMD-AGI/Hyperloom

⭐ 304 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**自动优化 AMD GPU 上 LLM 推理负载的多智能体系统**

ROCm Hyperloom 是一个多智能体框架（harness），对 AMD Instinct GPU 上的推理负载进行分析、搜索框架与内核级优化并逐项端到端验证，有效结果写入配方知识库供后续会话复用。支持文本生成、图像生成与自定义流水线，工作于 vLLM、SGLang、xDiT 框架之上。通过 Coordinator 编排阶段化循环（基线测量→框架优化→内核优化→验证），基准由协调器而非模型执行，未通过验证的修改被回滚。MIT 许可，声明已向上游合并 62 项优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体闭环：input → optimize → validate → learn，带硬性循环上限
- 配方知识库按字段放宽检索，实现跨会话的配置热启动
- 基准测试由协调器执行，agent 预测的增益不作为保留依据
- 内核优化委托 GEAK 或 KernelForge 后端，支持 HIP/Triton/FlyDSL

## 适用场景

- 为 AMD Instinct GPU 上的推理负载自动搜索服务配置与内核优化
- 将优化会话的有效配置沉淀为知识库供后续负载复用
- 对框架与内核修改做端到端验证与自动回滚

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L128: |Framework|SGLang, vLLM, xDiT|
> L131: |LLM backend|Claude, Codex, DeepSeek Harness (opt-in)|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 263 --> 307
    line [266, 267, 269, 270, 271, 272, 274, 276, 281, 282, 284, 287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 304]
```

2026-11-10 266 → 2026-12-09 304（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b8907ceff7ef` · [字段定义](../../DATASET.md)*
