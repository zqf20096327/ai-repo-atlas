# bghira/SimpleTuner

⭐ 2,965 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/bghira/SimpleTuner) · 个人维护

**面向图像/视频/音频扩散模型的开源微调训练工具包**

以代码易读为设计目标的扩散模型微调工具包，统一支持图像、视频、音频三类生成模型的训练。提供 Web UI 管理训练生命周期、多 GPU 分布式训练、嵌入缓存、宽高比分桶、DeepSpeed/FSDP2 显存优化，并内置多用户训练平台（worker 编排、SSO、RBAC、配额与审批流）。附 30 余个模型家族的逐模型 Quickstart 指南；多数模型可在 24G 显存 GPU 上训练，部分经优化后 16G 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一流水线覆盖图像、视频、音频生成模型训练
- DeepSpeed 与 FSDP2 分片/卸载以在较小 GPU 上训练大模型
- 多用户平台：worker 编排、SSO(LDAP/OIDC)、RBAC、配额与审批
- 支持 LoRA/LyCORIS/全量训练及 ComfyUI 风格 LoRA 键格式

## 适用场景

- 微调 Flux、SD3、SDXL 等图像扩散模型
- 训练 Wan Video、LTX Video 等文生视频模型
- 通过 Web UI 与多 worker 编排管理团队训练任务
- 在 24G/16G 显存 GPU 上通过优化方案训练大模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L32: SimpleTuner provides comprehensive training support across multiple diffusion model architectures with consistent f
> L37: - **Multi-modal training** - Unified pipeline for **Image, Video, and Audio** generative models
> L36: - **User-friendly web UI** - Manage your entire training lifecycle through a sleek dashboard

## 星数曲线

```mermaid
xychart-beta
    title "bghira/SimpleTuner 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2942 --> 2968
    line [2950, 2951, 2944, 2954, 2956, 2957, 2958, 2959, 2961, 2962, 2963, 2964, 2965, 2966, 2965, 2965]
```

2026-11-01 2,950 → 2026-12-04 2,965（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f48da97ba67c` · [字段定义](../../DATASET.md)*
