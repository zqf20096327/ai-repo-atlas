# modelscope/DiffSynth-Studio

⭐ 13,483 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**面向开发者的开源 Diffusion 模型推理与训练引擎**

由 ModelScope 社区团队维护的 Diffusion 模型引擎，集成图像、视频、音频生成与画质评估类开源模型。提供跨磁盘/内存/显存的动态显存管理、NF4/INT8 等量化（含自研 EntroPack 压缩库）、统一多 GPU 并行推理，以及覆盖基模型/LoRA/Adapter 的训练与分阶段拆分训练。开发者文档提供中英文版，并提供面向 AI 的 Agent Skills；另有 ComfyUI 节点包与 WebUI 训练工具等衍生项目。维护人力有限，旧版本特性不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 1,69 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- 集成图像/视频/音频生成与画质评估的开源 Diffusion 模型
- 跨磁盘/内存/显存调度，低显存消费级 GPU 可运行大模型
- NF4/INT8/EntroPack 多后端量化，支持在线量化与量化+LoRA 训练
- 统一多 GPU 并行推理与分阶段拆分训练

## 适用场景

- 在低显存消费级 GPU 上推理大型 Diffusion 模型
- 对基模型或 LoRA/Adapter 进行训练与微调
- 在 ComfyUI 中以节点工作流运行 DiffSynth 推理
- 对模型权重做低比特量化以降低显存需求

## 场景标签

`图像生成` `视频生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: Welcome to the magical world of Diffusion models! DiffSynth-Studio is an open-source Diffusion model engine develop
> L20: * Model Support: The framework integrates mainstream open-source Diffusion models, covering image generation, video
> L23: * Arbitrary Training: Almost every model that supports inference also supports training, whether base models, LoRAs

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-Studio 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13351 --> 13495
    line [13363, 13364, 13367, 13368, 13373, 13378, 13385, 13411, 13422, 13424, 13429, 13438, 13442, 13446, 13447, 13448, 13452, 13457, 13462, 13465, 13468, 13470, 13473, 13483, 13483]
```

2026-11-12 13,363 → 2026-12-11 13,483（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3a85c7a5b390` · [字段定义](../../DATASET.md)*
