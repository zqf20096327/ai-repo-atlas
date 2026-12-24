# AEON-7/Qwen3.6-27B-AEON-Ultimate-Uncensored-MLX

⭐ 43 · Python · 推送 2026-11-25 · [GitHub](https://github.com/AEON-7/Qwen3.6-27B-AEON-Ultimate-Uncensored-MLX) · [官网](https://huggingface.co/AEON-7/Qwen3.6-27B-AEON-Ultimate-Uncensored-Multimodal-MLX-8bit) · 个人维护

**Qwen3.6-27B AEON 模型的 Apple Silicon MLX 量化发布**

将 AEON-7/Qwen3.6-27B-AEON-Uncensored 模型转换为原生 MLX 格式的权重发布，提供 8-bit（29.5 GB）与 FP4（16 GB）两种量化版本及一个 821 MB 的 MTP 推测草稿头。选择性量化保留 Gated-DeltaNet/SSM 动态、视觉塔与 MTP 头为 BF16。README 给出基于 mlx-vlm 的启动命令，本地服务暴露 OpenAI 格式端点，支持多模态输入、前缀缓存与无损自推测解码。使用需 Apple Silicon 且统一内存 ≥24 GB（FP4）或 36-48 GB+（8-bit）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种原生 MLX 构建：8-bit 29.5 GB 与 FP4 16 GB，另有 MTP 草稿头
- MTP 自推测解码，README 报告最高 1.78× 无损加速（每 token 均验证）
- 选择性量化：Gated-DeltaNet/SSM、视觉塔、MTP 头保持 BF16
- OpenAI 端点格式本地服务，支持图像输入与前缀缓存（APC_ENABLED=1）

## 适用场景

- 在 MacBook 上本地运行 27B 多模态模型
- 通过本地 OpenAI 兼容端点接入自己的应用
- 在统一内存受限的 Mac 上用 FP4+MTP 获得更快解码

## 场景标签

`多模态` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L17: > **The Apple-Silicon member of the Qwen3.6-27B-AEON family.** Two native MLX builds of `AEON-7/Qwen3.6-27B-AEON-Ul
> L25: **0 → running on a fresh Mac** (no Python, no tools needed) — `uv` installs a correct Python + the deps for you. Th
> L141: |**Apple Silicon (M1+), 24 GB**|**MLX-FP4** (this release)|16 GB on disk, ~17 GB peak, 15 tok/s (26.5 +MTP)|

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Qwen3.6-27B-AEON-Ultimate-Uncensored-MLX 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-16 43 → 2026-12-24 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0e77de410839` · [字段定义](../../DATASET.md)*
