# AMD-AGI/Hyperloom

⭐ 353 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**AMD GPU 上自动优化 LLM 推理工作负载的多智能体工具**

ROCm Hyperloom 是一个多智能体框架（harness），在 AMD Instinct 与 Radeon GPU 上自主优化推理工作负载：每个会话先测量基线并剖析瓶颈，多个专家 agent 在独立 worktree 的分支上并行尝试服务配置、环境、框架源码与内核改动，所有候选经端到端沙箱实测、噪声阈值与准确率门控后择优整合，获胜配置写入配方知识库供后续会话复用。支持文本/图像生成与自定义管线，目标框架为 vLLM、SGLang、xDiT；平台经 MI300X/MI325X/MI355X 验证，其余 AMD GPU 未测试。LLM 后端可选 Claude、Codex、DeepSeek Harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 闭环优化流程：基线测量→并行分支探索→端到端验证→配方入库
- 所有候选由工具箱实测，须通过噪声阈值与准确率门控才能保留
- 配方知识库按模型/硬件/框架/精度匹配，支持跨版本 warm-start
- 截至 2026-12-02 有 62 项优化被合入 vLLM/SGLang 上游

## 适用场景

- 在 AMD Instinct GPU 上自动寻找 vLLM/SGLang 的最优服务配置
- 新模型上线时复用历史配方减少重复调优
- 通过平台审计脚本检查影响基准结果的主机与 BIOS 设置

## 场景标签

`多智能体` `图像生成` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L14: It supports text generation, image generation, and custom pipelines on vLLM,
> L126: |Framework|SGLang, vLLM, xDiT|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 281 --> 359
    line [287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 304, 307, 308, 312, 313, 314, 317, 322, 325, 327, 328, 331, 336, 338, 353]
```

2026-11-26 287 → 2026-12-25 353（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6fb6dd11dd72` · [字段定义](../../DATASET.md)*
