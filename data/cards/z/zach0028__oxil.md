# zach0028/oxil

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/zach0028/oxil) · 个人维护

**面向 Apple Silicon 的 Rust+Metal 本地 LLM/VLM 推理引擎**

OXIL 是用 Rust 与 C++20 基于 libmlx 编写、带手写 Metal 内核的本地 LLM/VLM 推理引擎，目标平台为 macOS 14+ 的 Apple Silicon。围绕 Qwen4-35B-A3B 混合架构设计，提供三级缓存（HotSessionPool 内存、HYPIC 状态组合、NVMe SSD mmap 存储）、TQ4 量化 KV、DFlash2/MTP 投机解码，支持图片与视频输入，随附 oxil-server 与按 Mac 内存档位选模型的 setup 流程。基准与质量校验均基于 2021 M1 Max 64 GB 的自测数据，多架构支持仍在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 三级缓存架构：4 会话 HotSessionPool、HYPIC 状态代数组合、NVMe SSD mmap 冷恢复
- 手写 Metal 内核覆盖 2–8 位 MLX 量化权重，含 NVMe PLE 内存卸载
- 支持图片与视频输入（ViT OCR、ffmpeg 视频帧）
- 提供 HumanEval 与 BF16 logits 对比的校验脚本

## 适用场景

- 在 MacBook 上本地运行长上下文编码 agent 会话
- 按 Mac 内存档位选择并拉取 MLX 模型检查点
- 本地进行图片与视频的视觉问答

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L23: > **Current scope (`v0.1`)**: OXIL is built around `Qwen4-35B-A3B`'s hybrid architecture (`30` Gated DeltaNet + `10
> L91: ## Quickstart

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 71
    line [14, 52, 57, 66]
```

2026-12-14 14 → 2026-12-18 66（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bd9c7783c76a` · [字段定义](../../DATASET.md)*
