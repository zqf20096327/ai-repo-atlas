# bghira/SimpleTuner

⭐ 2,972 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/bghira/SimpleTuner) · 个人维护

**面向图像/视频/音频扩散模型的微调训练套件**

SimpleTuner 是一个用于微调扩散与自回归生成模型的训练套件，覆盖图像、视频、音频三类模态及 LLM 文本继续预训练。提供 Web UI、CLI 与 API 三种操作入口，支持多 GPU/多节点分布式训练、DeepSpeed 与 FSDP2 分片、嵌入缓存、宽高比分桶、LoRA/LyCORIS 训练，并内置多用户企业功能（worker 编排、SSO、RBAC、配额、审批流）。多数模型可在 24G 显存训练，部分经优化可降至 16G。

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

- 统一 Web UI/CLI/API 支持扩散与自回归训练，覆盖图像/视频/音频多模态
- 多 GPU 与多节点分布式训练，DeepSpeed/FSDP2 优化器状态卸载与分片
- 磁盘缓存嵌入、宽高比分桶、LoRA/LyCORIS 与概念滑块训练
- 多用户平台功能：worker 编排、SSO/LDAP/OIDC、RBAC、配额与审批流

## 适用场景

- 微调 Flux、SDXL、Qwen Image 等图像生成模型
- 训练 Wan Video、LTX Video 等视频生成模型
- 在本地 GPU 上做 ACE-Step 文生音乐等音频模型训练
- 团队/企业内搭建多用户训练平台与配额管理

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L34: SimpleTuner supports diffusion and autoregressive training through the same WebUI, CLI and API.
> L39: - **Multi-modal training** - Unified pipeline for **Image, Video, and Audio** generative models
> L41: - **Multi-GPU and multi-node training** — SimpleTuner charges no fee for distributed training. You supply the hardw

## 星数曲线

```mermaid
xychart-beta
    title "bghira/SimpleTuner 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2960 --> 2973
    line [2961, 2962, 2963, 2964, 2965, 2966, 2965, 2966, 2967, 2966, 2967, 2968, 2970, 2971, 2972, 2972]
```

2026-11-24 2,961 → 2026-12-23 2,972（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `40d010a372f2` · [字段定义](../../DATASET.md)*
