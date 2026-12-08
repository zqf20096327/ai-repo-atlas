# vllm-project/vllm-ascend

⭐ 3,235 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**让 vLLM 在华为昇腾 NPU 上运行的社区硬件插件**

vLLM Ascend 是由社区维护的 vLLM 硬件插件，遵循 vLLM 社区的 Hardware pluggable RFC，以硬件可插拔接口将昇腾 NPU 与 vLLM 的集成解耦。通过该插件，Transformer 类、MoE、Embedding 及多模态大模型可在昇腾 NPU 上运行。运行前提为 Linux、Python 3.12、CANN 9.2.1、PyTorch/TorchNPU 及与插件同版本的 vLLM，支持 Atlas 800I A2/A3、Atlas 300I Duo 等硬件。项目由 vLLM 社区官方仓库承接，提供 Support Matrix、DeepWiki、博客与周会等配套资源。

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

- 遵循 Hardware pluggable RFC 的硬件可插拔接口，解耦 NPU 与 vLLM 集成
- 支持 Transformer 类、MoE、Embedding 与多模态大模型在昇腾 NPU 上运行
- 由 vLLM 社区官方创建的仓库，版本与 vLLM 对齐并经 Ascend CI 质量监控
- 提供 Support Matrix、DeepWiki 知识库与工程博客

## 适用场景

- 在华为昇腾 Atlas 服务器上部署 vLLM 推理服务
- 在昇腾 NPU 上运行 MoE、多模态等开源大模型
- 为 vLLM 做昇腾后端的二次开发与贡献

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L33: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L35: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3044 --> 3236
    line [3060, 3071, 3073, 3077, 3080, 3082, 3083, 3086, 3095, 3109, 3119, 3127, 3129, 3132, 3137, 3151, 3155, 3160, 3163, 3167, 3177, 3188, 3199, 3211, 3217, 3220, 3220]
```

2026-11-08 3,060 → 2026-12-08 3,220（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4742a8ccb231` · [字段定义](../../DATASET.md)*
