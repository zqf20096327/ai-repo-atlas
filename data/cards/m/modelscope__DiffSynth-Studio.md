# modelscope/DiffSynth-Studio

⭐ 13,473 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**给开发者的开源 Diffusion 模型推理与训练引擎**

由 ModelScope 社区团队维护的 Diffusion 模型框架，集成图像、视频、音频生成及画质评估模型，提供推理与训练两条路径。核心机制包括跨磁盘/内存/显存的参数动态调度、NF4/INT8 等量化（含 EntroPack 压缩库）、低显存消费级 GPU 推理与 LoRA 训练、统一多 GPU 并行推理。README 说明当前开发者人手有限，新功能开发与 issue 响应速度受限；旧版本主要功能不再维护，需切换历史版本使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 1,69 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- 集成图像/视频/音频生成与画质评估的开源 Diffusion 模型
- 显存动态调度与 NF4/INT8 量化，低显存 GPU 可运行大模型
- 支持推理的模型基本均可训练（基模型/LoRA/Adapter），并提供分阶段拆分训练
- 提供统一 QuantizeConfig 量化入口与多 GPU 并行推理

## 适用场景

- 在消费级 GPU 上运行大型扩散模型推理
- 为图像/视频/音频生成模型做 LoRA 或全量训练
- 在 ComfyUI 中以节点形式搭建生成工作流
- 加载量化模型降低显存占用

## 场景标签

`图像生成` `视频生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: Welcome to the magical world of Diffusion models! DiffSynth-Studio is an open-source Diffusion model engine develop
> L20: * Model Support: The framework integrates mainstream open-source Diffusion models, covering image generation, video
> L23: * Arbitrary Training: Almost every model that supports inference also supports training, whether base models, LoRAs

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-Studio 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13340 --> 13481
    line [13351, 13354, 13360, 13363, 13364, 13367, 13368, 13373, 13378, 13385, 13411, 13422, 13424, 13429, 13438, 13442, 13446, 13447, 13448, 13452, 13457, 13462, 13465, 13468, 13470, 13470]
```

2026-11-08 13,351 → 2026-12-08 13,470（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3397666dc466` · [字段定义](../../DATASET.md)*
