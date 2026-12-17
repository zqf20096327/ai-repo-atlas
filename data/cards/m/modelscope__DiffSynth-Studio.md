# modelscope/DiffSynth-Studio

⭐ 13,506 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelscope/DiffSynth-Studio) · 组织维护 · 中文 README

**开源 Diffusion 模型引擎：集成图像/视频/音频生成与训练框架**

由 ModelScope 社区团队维护的 Diffusion 模型引擎，集成主流开源扩散模型，覆盖图像生成、视频生成、音频生成与图像质量评估。框架提供显存管理（参数在磁盘/内存/显存间动态调度）、NF4/INT8 量化以降低推理与 LoRA 训练的显存需求，并支持对多数可推理模型进行训练（基模型、LoRA、Adapter）。附带多 GPU 并行推理、KV-Cache 上下文压缩（EntroPack/SVD 等）能力，并衍生 ComfyUI 节点包与 LoRA 训练 WebUI。项目声明开发人力有限，旧版本特性不再维护。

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

- 集成图像、视频、音频生成与图像质量评估模型
- 显存动态调度与 NF4/INT8 量化，低显存消费级 GPU 可运行推理与 LoRA 训练
- 统一多 GPU 并行推理与 EntroPack/SVD/Cholesky-QR 上下文压缩
- 推理支持的模型多数同时支持训练（基模型/LoRA/Adapter）

## 适用场景

- 在低显存消费级 GPU 上运行大型扩散模型推理
- 对图像/视频生成模型做 LoRA 或全量微调
- 通过 ComfyUI 节点构建生成模型工作流
- 私有化部署 LoRA 训练服务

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
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 13366 --> 13519
    line [13378, 13385, 13411, 13422, 13424, 13429, 13438, 13442, 13446, 13447, 13448, 13452, 13457, 13462, 13465, 13468, 13470, 13473, 13483, 13487, 13494, 13498, 13502, 13507, 13506]
```

2026-11-18 13,378 → 2026-12-17 13,506（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `86ed40d25404` · [字段定义](../../DATASET.md)*
