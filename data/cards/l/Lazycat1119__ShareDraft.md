# Lazycat1119/ShareDraft

⭐ 15 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Lazycat1119/ShareDraft) · [官网](https://lazycat1119.github.io/posts/sharedraft/) · 个人维护 · 中文 README

**复用同一草稿模型适配多目标 LLM 的推测解码训练框架**

ShareDraft 提供跨目标 LLM 复用预训练推测解码草稿器的训练工具链：将草稿核心冻结为逐位一致张量，通过 emb_proj/fc/out_proj 三个线性接口做隐空间坐标转换，用广义最小二乘（GLS）闭式初始化对齐，再在 2K–12K 样本上数小时完成适配。基于 SGLang 与 SpecForge 构建，附带补丁脚本、15 个内置预设、四阶段可恢复流水线，导出 checkpoint 可直接由 SGLang 加载服务。支持 4B→397B、MoE、跨模型家族与 DFlash/EAGLE-3/DSpark 三类草稿器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结草稿核心逐位一致（max_abs_diff=0.0），8 个目标共享单份核心可减少 80.9% 草稿显存
- GLS 闭式初始化 + 线性接口，仅在 2K–12K 样本上训练 7.2%–9.1% 参数
- 0 步量化复用：BF16 草稿器直接接入 FP8/AWQ 目标无需训练
- 15 个内置预设覆盖 DFlash/EAGLE-3/DSpark 与跨家族迁移（可选用 LoRA/渐进解冻）

## 适用场景

- 为已部署的量化目标模型低成本适配推测解码草稿器
- 多个目标模型共享一份 GPU 常驻草稿核心以节省显存
- 跨注意力算子或跨模型家族迁移现有草稿器

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L28: **ShareDraft** lets you reuse a single pretrained speculative drafter across new target LLMs—without retraining fro
> L69: ShareDraft builds on **SGLang** (`>=0.5.14`) and **SpecForge** (`v0.2.x`, with `specforge/modeling/draft/dflash.py`
> L217: Load any exported ShareDraft checkpoint directly with SGLang—no custom serving wrapper required:

## 星数曲线

```mermaid
xychart-beta
    title "Lazycat1119/ShareDraft 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 16
    line [9, 15, 15]
```

2026-12-30 9 → 2027-01-01 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `182745cd3e1b` · [字段定义](../../DATASET.md)*
