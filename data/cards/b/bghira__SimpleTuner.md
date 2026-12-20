# bghira/SimpleTuner

⭐ 2,971 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/bghira/SimpleTuner) · 个人维护

**面向图像/视频/音频扩散模型的通用微调训练套件**

以简洁为设计目标的扩散模型微调工具箱，统一流水线覆盖图像、视频与音频生成模型的训练，支持 LoRA/LyCORIS/全量微调、多 GPU 分布式、DeepSpeed/FSDP2 分片、S3 云存储直读、嵌入缓存与宽高比分桶。提供 Web UI 管理训练生命周期，并内置多用户/企业功能：GPU worker 编排、SSO、RBAC、配额、审批流与审计日志。文档含各模型家族的 Quickstart 指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一流水线训练图像、视频、音频生成模型（ACE-Step 文生音乐、HeartMuLa 文生音频）
- 支持 30+ 模型家族并维护各模型许可与商用信息表
- DeepSpeed 与 FSDP2 分片、多数模型 24G GPU 可训、部分 16G 可训
- 多用户平台：worker 编排、RBAC、配额、审批工作流与审计日志

## 适用场景

- 为 Flux、SDXL、Qwen Image 等模型微调 LoRA
- 用自有图片/视频/音频数据集训练定制生成模型
- 团队内搭建多用户 GPU 训练平台与作业队列
- 小显存机器通过 DeepSpeed 卸载训练大模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **SimpleTuner** is geared towards simplicity, with a focus on making the code easily understood. This codebase serve
> L32: SimpleTuner provides comprehensive training support across multiple diffusion model architectures with consistent f
> L37: - **Multi-modal training** - Unified pipeline for **Image, Video, and Audio** generative models

## 星数曲线

```mermaid
xychart-beta
    title "bghira/SimpleTuner 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2960 --> 2972
    line [2961, 2962, 2963, 2964, 2965, 2966, 2965, 2966, 2967, 2966, 2967, 2968, 2970, 2971, 2971]
```

2026-11-21 2,961 → 2026-12-20 2,971（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3f21c062aa52` · [字段定义](../../DATASET.md)*
