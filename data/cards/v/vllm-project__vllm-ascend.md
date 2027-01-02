# vllm-project/vllm-ascend

⭐ 3,617 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**vLLM 的华为昇腾 NPU 硬件插件，社区维护**

vllm-ascend 是 vLLM 社区官方仓库下的硬件插件，遵循 Hardware pluggable RFC，提供可插拔接口将昇腾 NPU 与 vLLM 解耦集成。支持在昇腾 NPU 上运行 Transformer、MoE、Embedding 及多模态大模型。要求 Linux、Python 3.12、CANN 9.2.1、TorchNPU 及与插件同版本的 vLLM，硬件覆盖 Atlas 800I A2/A3、Atlas 300I Duo 与 950 系列产品。提供 Support Matrix 查询支持模型与特性，按 vLLM 版本同步发版并通过 Ascend CI 监控质量。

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

- 基于 Hardware pluggable RFC 的可插拔硬件接口，与 vLLM 解耦
- 支持 Transformer、MoE、Embedding、多模态模型在昇腾 NPU 运行
- 版本随 vLLM 同步发版，main 分支由 Ascend CI 持续质量监控
- 提供 Support Matrix、DeepWiki 知识库与社区周会

## 适用场景

- 在华为昇腾 NPU 上部署和运行 vLLM 推理服务
- 在昇腾环境运行 MoE、多模态等开源大模型
- 对 vllm-ascend 做二次开发或贡献代码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L37: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ
> L55: - Hardware: Atlas 800I A2 series, Atlas 800I A3 series, Atlas 300I Duo, 950PR&950DT Products

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3158 --> 3657
    line [3199, 3211, 3217, 3220, 3235, 3249, 3261, 3265, 3269, 3271, 3285, 3291, 3449, 3493, 3540, 3545, 3555, 3561, 3574, 3581, 3591, 3596, 3597, 3608, 3612, 3616, 3616]
```

2026-12-04 3,199 → 2027-01-02 3,616（+417）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d4861b94e13c` · [字段定义](../../DATASET.md)*
