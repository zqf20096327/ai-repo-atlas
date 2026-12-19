# sgl-project/sglang

⭐ 40,020 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sgl-project/sglang) · [官网](https://sglang.io) · 组织维护

**面向开发者的 LLM/多模态推理服务框架**

开源推理框架，覆盖大语言、视觉语言与扩散模型，面向 agentic 负载、大规模服务与 RL rollout 场景；内置 SGLang Diffusion 引擎提供图像、视频、音频与动作生成。通过 Docker 镜像或 pip/uv 安装，提供文档、Cookbook 与按硬件平台给出的启动命令，并维护包含扩散、语音、投机解码、RL 训练集成与部署编排的周边生态。由 LMSYS 托管，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 33,448 位贡献者
- 涨星:近 1 天 **+43**(自 20261016 起算)
- 安装:pypi 包 `sglang` 月下载 2,984,581

## 能力要点

- 支持 LLM、视觉语言与扩散模型的推理服务
- 覆盖 NVIDIA/AMD/TPU/Intel/Apple Silicon/华为昇腾等多平台硬件
- 内置 SGLang Diffusion 引擎与 SGLang Omni 语音服务（TTS/ASR）
- 配套生态：SpecForge、SGLang-TorchTPU、SGL-JAX 等

## 适用场景

- 为 agent 应用部署大规模模型推理服务
- 在 TPU/昇腾等异构硬件上运行模型服务
- 为 RL 训练框架提供 rollout 生成后端
- 部署图像/视频/音频生成模型

## 场景标签

`推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: SGLang is an open-source inference framework for large language, vision-language, and diffusion models, optimized f
> L73: |Deployment and Orchestration|RBG, llm-d, Ray Serve, NVIDIA Dynamo|Deploy and scale SGLang inference services with 

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38750 --> 40100
    line [38862, 38885, 38905, 38937, 38990, 39065, 39102, 39135, 39164, 39184, 39227, 39295, 39351, 39410, 39442, 39469, 39545, 39638, 39680, 39721, 39776, 39805, 39866, 39894, 39949, 39988]
```

2026-11-20 38,862 → 2026-12-19 39,988（+1,126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f0db74450b02` · [字段定义](../../DATASET.md)*
