# modelscope/DiffSynth-Studio

⭐ 13,494 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**开源 Diffusion 模型引擎：整合图像/视频/音频生成与训练**

由 ModelScope 社区团队维护的开源 Diffusion 模型引擎，集成主流开源扩散模型，覆盖图像生成、视频生成、音频生成与图像质量评估。框架提供显存管理（参数在磁盘/内存/显存间动态调度）、NF4/INT8 等参数量化、以及覆盖基础模型与 LoRA/Adapter 的训练支持，使低显存消费级 GPU 可运行大模型推理与训练。另提供 ComfyUI 节点包与 LoRA 训练 WebUI 等周边项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 集成主流开源 Diffusion 模型：图像/视频/音频生成与图像质量评估
- 显存动态调度与 NF4/INT8 量化，低显存消费级 GPU 可推理大模型
- 支持基础模型、LoRA 及 Adapter 的训练与分阶段拆分训练
- 发布 EntroPack 张量压缩库作为量化后端，支持任意目标码率压缩

## 适用场景

- 在低显存消费级 GPU 上运行大模型图像/视频生成推理
- 为扩散模型做 LoRA 微调与量化训练
- 通过 ComfyUI 节点构建生成模型工作流

## 场景标签

`图像生成` `视频生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: Welcome to the magical world of Diffusion models! DiffSynth-Studio is an open-source Diffusion model engine develop
> L20: * Model Support: The framework integrates mainstream open-source Diffusion models, covering image generation, video
> L21: * VRAM Management: Dynamically schedules model parameters across disk, memory, and VRAM, allowing consumer-grade GP

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-Studio 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 13355 --> 13506
    line [13367, 13368, 13373, 13378, 13385, 13411, 13422, 13424, 13429, 13438, 13442, 13446, 13447, 13448, 13452, 13457, 13462, 13465, 13468, 13470, 13473, 13483, 13487, 13494]
```

2026-11-14 13,367 → 2026-12-13 13,494（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `302b000e928a` · [字段定义](../../DATASET.md)*
