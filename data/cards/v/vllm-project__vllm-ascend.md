# vllm-project/vllm-ascend

⭐ 3,608 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**在华为昇腾 NPU 上运行 vLLM 的社区硬件插件**

vLLM Ascend 是由社区维护的 vLLM 硬件插件，遵循 vLLM 的 Hardware Pluggable RFC，通过硬件可插拔接口解耦昇腾 NPU 与 vLLM 的集成。用户安装本插件并搭配对应版本的 vLLM、CANN、TorchNPU 后，可在 Atlas 系列 NPU 上运行 Transformer、MoE、Embedding 及多模态等开源模型。README 提供版本发布记录、支持矩阵链接、分支维护策略与每周例会信息；快速开始指向官方 QuickStart/Installation 文档。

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

- 实现 vLLM Hardware Pluggable 接口，解耦昇腾 NPU 集成
- 支持 Transformer、MoE、Embedding、多模态 LLM 在昇腾 NPU 上运行
- 提供 main 与 releases/vX.Y.Z 分支并配套 Ascend CI 质量监控
- 附 DeepWiki 知识库与 Blog 工程实践文章

## 适用场景

- 在华为 Atlas 800I/950 系列等昇腾硬件上部署 vLLM 推理服务
- 在昇腾 NPU 上运行 MoE 与多模态等开源大模型
- 参与 vLLM 昇腾后端的开发与二次开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L37: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3123 --> 3652
    line [3167, 3177, 3188, 3199, 3211, 3217, 3220, 3235, 3249, 3261, 3265, 3269, 3271, 3285, 3291, 3449, 3493, 3540, 3545, 3555, 3561, 3574, 3581, 3591, 3596, 3597, 3608]
```

2026-12-01 3,167 → 2026-12-30 3,608（+441）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `13930c8b7d6d` · [字段定义](../../DATASET.md)*
