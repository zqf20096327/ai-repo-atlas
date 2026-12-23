# modelscope/DiffSynth-Studio

⭐ 13,532 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**面向开发者/研究者的开源 Diffusion 模型推理与训练引擎**

由 ModelScope 社区团队开发维护的开源 Diffusion 模型引擎，集成覆盖图像生成、视频生成、音频生成与图像质量评估的主流开源 Diffusion 模型。关键机制包括跨磁盘/内存/显存的动态参数调度、NF4 与 INT8 量化以降低推理与 LoRA 训练显存需求、统一多 GPU 并行推理，以及几乎对所有可推理模型开放训练（基模型、LoRA、Adapter）。可从 PyPI 安装，另有基于本引擎的 ComfyUI 节点包与 WebUI LoRA 训练工具；项目自述开发人力有限，迭代速度受限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 1,69 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- 集成图像/视频/音频生成与图像质量评估类开源 Diffusion 模型
- 显存动态调度与 NF4/INT8 量化，支持低显存消费级 GPU 运行大模型
- 统一多 GPU 并行推理；可推理模型普遍支持训练（含 LoRA/Adapter）
- 提供面向 AI 的 Agent Skills 文档与衍生 ComfyUI/WebUI 包

## 适用场景

- 在低显存消费级 GPU 上进行大模型图像/视频生成推理
- 对 Diffusion 模型做 LoRA 训练与量化部署
- 在 ComfyUI 中以节点工作流方式运行模型推理

## 场景标签

`图像生成` `视频生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: Welcome to the magical world of Diffusion models! DiffSynth-Studio is an open-source Diffusion model engine develop
> L20: * Model Support: The framework integrates mainstream open-source Diffusion models, covering image generation, video

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-Studio 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13419 --> 13542
    line [13429, 13438, 13442, 13446, 13447, 13448, 13452, 13457, 13462, 13465, 13468, 13470, 13473, 13483, 13487, 13494, 13498, 13502, 13507, 13506, 13510, 13513, 13515, 13524, 13532]
```

2026-11-24 13,429 → 2026-12-23 13,532（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `364edbec313a` · [字段定义](../../DATASET.md)*
