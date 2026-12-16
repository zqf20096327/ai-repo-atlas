# bghira/SimpleTuner

⭐ 2,968 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/bghira/SimpleTuner) · 个人维护

**面向图像/视频/音频扩散模型的通用微调训练套件**

SimpleTuner 是一个训练工具包，聚焦以可读代码实现扩散模型微调：支持图像、视频、音频三类生成模型的统一训练管线，提供 Web UI 管理训练生命周期、多 GPU 分布式训练、嵌入缓存、宽高比分桶、DeepSpeed/FSDP2 分片与优化器卸载、S3 云存储直读训练等机制。内置多用户/企业功能，包括 worker 编排、SSO 登录、RBAC、配额与审批流、审计日志。README 以模型族表格列出 40+ 支持模型及各自许可证与商用条款；内存方面多数模型可在 24G GPU 上训练，部分经优化后可在 16G 上训练。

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

- 统一管线支持 Image/Video/Audio 三类扩散生成模型训练
- 多 GPU 训练、DeepSpeed/FSDP2 分片与优化器状态卸载
- 多用户平台：worker 编排、SSO(LDAP/OIDC)、RBAC、配额与审批流
- 列出 40+ 支持模型族及其许可证与商用条款

## 适用场景

- 微调 Flux、SDXL、Qwen-Image 等图像扩散模型
- 训练文本到视频或文本到音频的生成模型
- 为团队搭建带权限与配额的多用户训练平台
- 在显存受限的 GPU 上通过 DeepSpeed 训练大模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L32: SimpleTuner provides comprehensive training support across multiple diffusion model architectures with consistent f
> L37: - **Multi-modal training** - Unified pipeline for **Image, Video, and Audio** generative models
> L51: SimpleTuner includes a complete multi-user training platform with enterprise-grade features—**free and open source,

## 星数曲线

```mermaid
xychart-beta
    title "bghira/SimpleTuner 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2958 --> 2969
    line [2959, 2961, 2962, 2963, 2964, 2965, 2966, 2965, 2966, 2967, 2966, 2967, 2968, 2968]
```

2026-11-17 2,959 → 2026-12-16 2,968（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ea116ad8a239` · [字段定义](../../DATASET.md)*
