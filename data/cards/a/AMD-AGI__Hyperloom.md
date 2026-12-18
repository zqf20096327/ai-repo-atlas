# AMD-AGI/Hyperloom

⭐ 325 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**在 AMD GPU 上自动优化 LLM 推理负载的多智能体框架**

ROCm Hyperloom 是面向 AMD Instinct/Radeon GPU 的多智能体推理优化框架：对负载建立基线画像，按树状分支并行探索服务配置、框架源码与 GPU 内核改动，每个候选在沙箱中端到端测量并通过精度门控后才保留，获胜配置写入配方知识库供后续会话热启动。支持文本生成、图像生成与自定义管线，目标框架为 vLLM、SGLang、xDiT，截至 2026-12-02 已有 62 项优化以 PR 形式合入上游。LLM 后端可选 Claude、Codex、DeepSeek Harness。MIT 许可，README 未给完整安装步骤，仅给出 Quickstart 指引与 `hyperloom run` 启动命令。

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

- 多智能体闭环（Prelude→Explore→Final→Close），由实测结果而非模型预测决定保留
- 配方知识库按模型/硬件/框架/精度匹配，支持跨版本热启动
- 支持 HIP、Triton、FlyDSL 内核语言与 KernelForge 内核后端
- 附带主机 CPU/BIOS 调优审计脚本（platform_audit 等）

## 适用场景

- 在 MI300X 等 AMD GPU 上自动调优推理吞吐与延迟
- 新模型上线时复用知识库中的历史配方加速优化
- 排查主机 CPU/BIOS 设置对基准结果的干扰

## 场景标签

`多智能体` `推理引擎` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L14: It supports text generation, image generation, and custom pipelines on vLLM,
> L126: |Framework|SGLang, vLLM, xDiT|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 277 --> 326
    line [281, 282, 284, 287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 304, 307, 308, 312, 313, 314, 317, 322]
```

2026-11-19 281 → 2026-12-18 322（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c3f3c5f7bc29` · [字段定义](../../DATASET.md)*
