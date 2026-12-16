# vllm-project/vllm-ascend

⭐ 3,285 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**让 vLLM 在华为昇腾 NPU 上运行的社区硬件插件**

vLLM Ascend 是 vLLM 社区官方仓库下维护的硬件插件，遵循 Hardware pluggable RFC 提供可插拔硬件接口，将昇腾 NPU 与 vLLM 的集成解耦。通过该插件，Transformer 类、MoE、Embedding 及多模态 LLM 可在昇腾 NPU 上运行。需要 Python 3.12、CANN、PyTorch/TorchNPU 与对应版本 vLLM，硬件支持 Atlas 800I A2/A3、Atlas 300I Duo 及 950PR&950DT。提供英文与中文文档、Support Matrix、DeepWiki 知识库、博客与每周例会。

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

- 遵循 vLLM Hardware pluggable RFC 的可插拔硬件接口
- 支持 Transformer 类、MoE、Embedding 与多模态 LLM 在昇腾 NPU 运行
- 与 vLLM 版本对齐的分支与发布策略，含 Ascend CI 质量监控
- 提供 DeepWiki 知识库与博客（工程实践、性能分析）

## 适用场景

- 在华为昇腾 NPU 上部署大模型推理服务
- 在昇腾环境运行微调/评测/强化学习场景的推理后端（配合 LLaMA-Factory/verl/TRL/GPUStack 等用户案例）
- 为 vLLM 贡献昇腾后端的二次开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L36: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3067 --> 3304
    line [3086, 3095, 3109, 3119, 3127, 3129, 3132, 3137, 3151, 3155, 3160, 3163, 3167, 3177, 3188, 3199, 3211, 3217, 3220, 3235, 3249, 3261, 3265, 3269, 3271, 3285]
```

2026-11-17 3,086 → 2026-12-16 3,285（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6b4fa7408296` · [字段定义](../../DATASET.md)*
