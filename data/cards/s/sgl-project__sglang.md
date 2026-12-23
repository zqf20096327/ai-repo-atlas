# sgl-project/sglang

⭐ 40,114 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sgl-project/sglang) · [官网](https://sglang.io) · 组织维护

**LLM 与多模态模型的服务推理框架，面向大规模部署**

由 LMSYS 托管的开源推理框架，支持大语言、视觉语言与扩散模型的推理服务，针对 agent 工作负载、大规模服务与 RL rollout 场景优化。内置 SGLang Diffusion 引擎负责图像、视频、音频与动作生成，SGLang Omni 提供语音服务。通过 Docker 镜像或 PyPI 包安装，支持 NVIDIA/AMD GPU、TPU、NPU、CPU 与 Apple Silicon 等多种硬件平台，配套 SpecForge 推测解码等生态项目。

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

- 支持 LLM、视觉语言与扩散模型推理，内置图像/视频/音频生成引擎
- 硬件覆盖 NVIDIA、AMD、TPU、华为昇腾、摩尔线程、Apple Silicon 等平台
- 提供 Docker 镜像与 PyPI 包两种安装途径
- 生态含 SpecForge 推测解码草稿模型训练与多个 RL rollout 集成框架

## 适用场景

- 部署大规模 LLM 推理服务并做路由与负载均衡
- 为 RL 训练框架提供 rollout 生成
- 在多类国产与自研加速硬件上运行模型服务
- 提供 TTS 与 ASR 的音频模型服务

## 场景标签

`推理引擎` `强化学习` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L15: SGLang is an open-source inference framework for large language, vision-language, and diffusion models, optimized f
> L73: |Deployment and Orchestration|RBG, llm-d, Ray Serve, NVIDIA Dynamo|Deploy and scale SGLang inference services with 

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 38820 --> 40231
    line [38937, 38990, 39065, 39102, 39135, 39164, 39184, 39227, 39295, 39351, 39410, 39442, 39469, 39545, 39638, 39680, 39721, 39776, 39805, 39866, 39894, 39949, 39988, 40020, 40044, 40083, 40114]
```

2026-11-24 38,937 → 2026-12-23 40,114（+1,177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `09207de03f61` · [字段定义](../../DATASET.md)*
