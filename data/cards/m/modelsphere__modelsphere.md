# modelsphere/modelsphere

⭐ 675 · Shell · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/modelsphere/modelsphere) · [官网](https://modelsphere.tech) · 组织维护 · 中文 README

**面向企业的 LLM 推理部署与运维平台**

ModelSphere 是一个开源 LLM 推理基础设施，在 Kubernetes 上部署和运维模型服务：通过 helmfile 安装路由层、自动伸缩组件与 sglang/vllm 引擎 charts，支持基于 TTFT 等实时指标的动态限流、Prefill/Decode 分离、L3 KV cache 共享、生成中断恢复与空闲算力 AutoTune。适配 NVIDIA GPU、华为昇腾等异构加速器，提供 GUI 控制台部署模型，并支持 Docker 无 Kubernetes 部署路径与离线安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 TTFT/输出速度等服务质量指标的动态限流
- Prefill/Decode 分离与统一 L3 KV cache 池
- 生成中断时迁移请求到健康实例并续写
- 覆盖 NVIDIA GPU、华为昇腾、Iluvatar CoreX 等异构加速器

## 适用场景

- 在 Kubernetes 集群上生产化部署和扩缩 LLM 服务
- 混合使用 NVIDIA GPU 与昇腾加速器统一推理运维
- 通过控制台一键部署新发布模型
- 离线/内网环境部署 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: ModelSphere is an open-source LLM inference platform designed to make production-grade model serving simple, effici
> L23: - **Broad Heterogeneous Accelerator Support.** Provides a unified serving stack across NVIDIA GPUs, Huawei Ascend, 

## 星数曲线

```mermaid
xychart-beta
    title "modelsphere/modelsphere 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 146 --> 722
    line [194, 195, 196, 197, 199, 275, 328, 372, 393, 409, 430, 454, 459, 506, 527, 582, 604, 630, 636, 654, 674]
```

2026-11-19 194 → 2026-12-18 674（+480）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `57fa0d6f3ba5` · [字段定义](../../DATASET.md)*
