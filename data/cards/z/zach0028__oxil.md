# zach0028/oxil

⭐ 73 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**面向 Apple Silicon 的 Rust/Metal 本地 LLM/VLM 推理引擎**

用 Rust + C++20 基于 libmlx 编写、含手写 Metal kernel 的低层 LLM/VLM 推理引擎，针对 Apple Silicon 统一内存优化。v0.1 围绕 Qwen4-35B-A3B 混合架构实现（Gated DeltaNet、QSA 稀疏注意力、MoE、ViT 视觉塔），提供单流 GPU 执行、4 槽 HotSessionPool、KV 缓存量化、PLE mmap 卸载、NVMe SSD 冷恢复（500K 上下文约 3.3 秒），内置 oxil-server 独立二进制与 oxil-bench 质量验证脚本，支持 OpenAI 兼容 HTTP 与图片/视频输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust+C++20 实现于 libmlx 之上，含手写 Metal kernel，无 Python/transformers 依赖
- 支持图片与视频（MP4）视觉输入及 OpenAI 兼容接口
- KV 缓存量化、PLE mmap、DFlash2/MTP 投机解码与 SSD 冷恢复机制
- 提供 HumanEval/NIAH/KLD 等验证脚本（verify_quality.py、bench_mac.py）

## 适用场景

- 在 64 GB MacBook 上本地运行长上下文编码 Agent（OpenCode、Claude Code）
- 本地部署支持图片/视频多模态输入的推理服务
- 对 MLX 量化 checkpoint 做吞吐与质量复现基准测试

## 场景标签

`推理引擎` `多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L23: > **Current scope (`v0.1`)**: OXIL is built around `Qwen4-35B-A3B`'s hybrid architecture (`30` Gated DeltaNet + `10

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9d0d05ef5038` · [字段定义](../../DATASET.md)*
