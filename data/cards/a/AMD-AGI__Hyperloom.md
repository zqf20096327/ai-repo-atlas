# AMD-AGI/Hyperloom

⭐ 303 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**AMD GPU 上自动优化 LLM 推理负载的多智能体工具**

ROCm Hyperloom 是一个多智能体编排工具，在 AMD Instinct GPU 上自主优化推理负载：剖析工作负载、搜索框架与 kernel 层面的优化、端到端验证每个候选，并把验证通过的结果写入配方知识库供后续会话复用。支持文本生成、图像生成与自定义管线，运行于 vLLM、SGLang、xDiT 框架。基准测试由协调器而非模型执行，未通过验证的更改会被回滚。面向需要在 AMD GPU 上调优推理服务的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 闭环优化流程：测量基线→框架/kernel 搜索→端到端验证→写入配方知识库
- 62 项优化已合并上游至 vLLM 与 SGLang（含吞吐与正确性修复）
- kernel 优化对接 GEAK 与 KernelForge 两种 AMD 后端
- 提供分区模式扫描与主机 CPU/BIOS 调优审计脚本

## 适用场景

- 在 MI300X/MI325X/MI355X 上自动搜索推理服务的最优配置
- 为新模型或新框架版本免去人工逐模型调优
- 将验证过的优化经验沉淀为知识库供后续会话复用

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L14: It supports text generation, image generation, and custom pipelines on vLLM,
> L128: |Framework|SGLang, vLLM, xDiT|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 261 --> 306
    line [264, 266, 267, 269, 270, 271, 272, 274, 276, 281, 282, 284, 287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 303]
```

2026-11-08 264 → 2026-12-08 303（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `65399b72fa06` · [字段定义](../../DATASET.md)*
