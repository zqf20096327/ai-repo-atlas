# vllm-project/vllm-ascend

⭐ 3,249 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**在华为昇腾 NPU 上运行 vLLM 的硬件插件**

由社区维护的 vLLM 硬件插件，遵循 vLLM 的 Hardware pluggable RFC，提供硬件可插拔接口，将昇腾 NPU 与 vLLM 的集成解耦。借助该插件，Transformer 类、MoE、Embedding、多模态等开源模型可在昇腾 NPU 上运行，支持大规模 EP 部署等场景。要求 Linux、Python 3.12、CANN、TorchNPU 及与插件同版本的 vLLM；vLLM 社区于 2025/02 官方建立本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遵循 vLLM Hardware pluggable RFC 的硬件可插拔接口
- 支持 Transformer、MoE、Embedding、多模态 LLM 在昇腾 NPU 上运行
- 由 vLLM 官方组织 vllm-project 托管并配套 Ascend CI 质量监控
- 提供 Support Matrix、DeepWiki 知识库与博客等文档资源

## 适用场景

- 在华为昇腾 Atlas 系列硬件上部署 LLM 推理服务
- 在昇腾上部署大规模 Expert Parallelism（EP）
- 微调/评估/强化学习工作流中接入昇腾推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L36: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3060 --> 3266
    line [3077, 3080, 3082, 3083, 3086, 3095, 3109, 3119, 3127, 3129, 3132, 3137, 3151, 3155, 3160, 3163, 3167, 3177, 3188, 3199, 3211, 3217, 3220, 3235, 3249, 3249]
```

2026-11-12 3,077 → 2026-12-11 3,249（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5cc8303135d0` · [字段定义](../../DATASET.md)*
