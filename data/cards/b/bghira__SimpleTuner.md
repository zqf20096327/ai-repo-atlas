# bghira/SimpleTuner

⭐ 2,978 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/bghira/SimpleTuner) · 个人维护

**图像/视频/音频扩散模型微调训练套件**

SimpleTuner 是面向扩散与自回归生成模型的训练工具，覆盖图像、视频、音频模态，并支持 LLM（如 Qwen4）的继续预训练与微调。提供 Web UI、CLI 与 API 三种操作界面，内置多 GPU/多节点分布式训练、嵌入缓存、宽高比分桶、LoRA/LyCORIS 训练、DeepSpeed 与 FSDP2 集成，以及含工作节点编排、SSO、RBAC、配额与审批流的多用户平台。多数模型可在 24G 显存 GPU 上训练。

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

- 统一 Web UI/CLI/API 管理图像、视频、音频生成模型训练
- 多 GPU/多节点分布式训练与 DeepSpeed、FSDP2 分片集成
- 支持 LoRA/LyCORIS、TREAD、AnyFlow 蒸馏等训练技术
- 内置多用户训练平台：RBAC、配额、审批流与审计日志

## 适用场景

- 在自己的 GPU 或云算力上微调 Flux、SDXL、Wan Video 等模型
- 为数据集批量生成标注（通过 CaptionFlow 集成）
- 团队内搭建带配额与审批的训练平台
- 在消费级 16-24G 显存设备上做 LoRA 训练

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Train large language models (LLMs) such as Qwen4 alongside image, video and audio models with **SimpleTuner**.
> L34: SimpleTuner supports diffusion and autoregressive training through the same WebUI, CLI and API.
> L41: - **Multi-GPU and multi-node training** — SimpleTuner charges no fee for distributed training. You supply the hardw

## 星数曲线

```mermaid
xychart-beta
    title "bghira/SimpleTuner 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2963 --> 2979
    line [2964, 2965, 2966, 2965, 2966, 2967, 2966, 2967, 2968, 2970, 2971, 2972, 2973, 2978]
```

2026-11-29 2,964 → 2026-12-28 2,978（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7d6037ad0c67` · [字段定义](../../DATASET.md)*
