# modelscope/DiffSynth-Studio

⭐ 13,560 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**ModelScope 团队维护的开源 Diffusion 模型推理与训练引擎**

由 ModelScope 社区团队开发维护的 Diffusion 模型引擎，集成图像生成、视频生成、音频生成与画质评估类的开源模型。核心机制包括跨磁盘/内存/显存的动态参数调度以支持低显存消费级 GPU 推理、NF4/INT8 等量化降低推理与 LoRA 训练显存需求、支持基础模型/LoRA/Adapter 的训练，以及统一的多 GPU 并行推理。配套提供 ComfyUI 节点包、LoRA 训练 WebUI 与产品化平台。README 声明开发人力有限，新功能进展较慢。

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

- 覆盖图像/视频/音频生成与画质评估模型的一体化框架
- 磁盘-内存-显存动态调度，低显存消费级 GPU 可运行大模型
- NF4/INT8 量化与 EntroPack 张量压缩后端
- 统一多 GPU 并行推理与全参/LoRA 训练支持

## 适用场景

- 在低显存消费级 GPU 上运行大型图像/视频生成模型
- 对扩散模型进行全参或 LoRA 微调训练
- 通过 ComfyUI 节点搭建生成工作流
- 音乐生成、音视频生成等多模态内容创作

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13447 --> 13570
    line [13457, 13462, 13465, 13468, 13470, 13473, 13483, 13487, 13494, 13498, 13502, 13507, 13506, 13510, 13513, 13515, 13524, 13532, 13536, 13541, 13546, 13548, 13558, 13560, 13560]
```

2026-12-03 13,457 → 2027-01-02 13,560（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72a2eaee7f8b` · [字段定义](../../DATASET.md)*
