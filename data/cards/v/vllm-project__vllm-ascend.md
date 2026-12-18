# vllm-project/vllm-ascend

⭐ 3,493 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**让 vLLM 在华为昇腾 NPU 上运行的社区硬件插件**

vllm-ascend 是 vLLM 官方组织下的社区维护硬件插件，遵循 vLLM 的 Hardware pluggable RFC，通过硬件可插拔接口将昇腾 NPU 与 vLLM 解耦集成。支持 Transformer、MoE、Embedding 及多模态等开源模型在 Ascend NPU 上运行。前置条件包括 Linux、Python 3.12、CANN、TorchNPU 与对应版本的 vLLM，硬件要求 Atlas 系列设备。项目由 SIG-Ascend 维护，设周会、DeepWiki 知识库与博客，按 vLLM 版本对齐分支管理。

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

- 实现 vLLM Hardware pluggable RFC 的硬件插件接口
- 支持 Transformer、MoE、Embedding、多模态模型在 Ascend NPU 运行
- 提供 Support Matrix 文档与 DeepWiki 社区知识库
- 版本与 vLLM 主版本对齐，经 Ascend CI 质量监控

## 适用场景

- 在华为昇腾 Atlas 服务器上部署 vLLM 推理服务
- 将现有 vLLM 部署迁移到 Ascend NPU 后端
- 参与昇腾推理后端的社区开发与适配

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L36: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ
> L59:  - PyTorch == 2.13.0+cpu, TorchNPU == 2.13.0.post1+dev20261216

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3075 --> 3483
    line [3109, 3119, 3127, 3129, 3132, 3137, 3151, 3155, 3160, 3163, 3167, 3177, 3188, 3199, 3211, 3217, 3220, 3235, 3249, 3261, 3265, 3269, 3271, 3285, 3291, 3449]
```

2026-11-19 3,109 → 2026-12-18 3,449（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c052e3ab8abc` · [字段定义](../../DATASET.md)*
