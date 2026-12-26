# vllm-project/vllm-ascend

⭐ 3,591 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vllm-project/vllm-ascend) · [官网](https://docs.vllm.ai/projects/ascend) · 组织维护 · 中文 README

**让 vLLM 在华为昇腾 NPU 上运行的社区硬件插件**

vllm-ascend 是 vLLM 社区官方仓库下维护的硬件插件，遵循 Hardware Pluggable RFC 提供可插拔硬件接口，将昇腾 NPU 与 vLLM 的集成解耦。通过该插件，Transformer、MoE、Embedding 及多模态 LLM 可在昇腾 NPU 上运行。运行要求 Linux、Python 3.12、CANN、TorchNPU 与对应版本的 vLLM，支持 Atlas 800I A2/A3、Atlas 300I Duo 等硬件；版本与 vLLM 主版本对应发布，社区维护 main 与 releases 分支并提供每周例会。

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

- 实现 vLLM Hardware Pluggable RFC 的可插拔硬件接口
- 支持 Transformer、MoE、Embedding、多模态 LLM 在昇腾 NPU 运行
- 与 vLLM 主版本对应的发布与分支维护策略
- 提供 DeepWiki 知识库与博客记录工程实践

## 适用场景

- 在华为昇腾 NPU 上部署和推理大模型
- 在昇腾环境运行 vLLM 的模型服务
- 参与 vLLM 昇腾后端适配的二次开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Asc
> L37: It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the princ

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-ascend 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3112 --> 3634
    line [3155, 3160, 3163, 3167, 3177, 3188, 3199, 3211, 3217, 3220, 3235, 3249, 3261, 3265, 3269, 3271, 3285, 3291, 3449, 3493, 3540, 3545, 3555, 3561, 3574, 3581, 3591]
```

2026-11-27 3,155 → 2026-12-26 3,591（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `51c8a8e9ca63` · [字段定义](../../DATASET.md)*
