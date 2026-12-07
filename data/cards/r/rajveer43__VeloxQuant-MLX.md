# rajveer43/VeloxQuant-MLX

⭐ 37 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rajveer43/VeloxQuant-MLX) · [官网](https://veloxquant.dev/) · 个人维护

**为 Apple Silicon 上的 mlx_lm 提供 KV-cache 量化压缩的推理库**

以 Python 库形式替换 mlx_lm 模型使用的 KV cache，通过 KVCacheConfig 接入 43 种来自已发表研究的压缩方法（量化、token 驱逐/合并、混合三类），关键路径含 Metal GPU kernel，已验证 Llama、Mistral、Qwen、Phi、Gemma、Falcon 等 12 个模型族，视觉语言模型经 mlx-vlm 支持。附带本地 Web 控制面板与 OpenAI 兼容推理服务器、CLI 方法推荐器。README 明确标注各方法成熟度（stable/beta/experimental）与研究改编差异，并给出基准测量口径与限制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 KVCacheConfig API 接入 43 种研究改编压缩方法（量化/驱逐/混合三类）
- 性能关键路径使用 JIT 编译的 Metal GPU kernel
- 本地 Web 控制面板与 OpenAI 兼容推理服务器（veloxquant serve / vlm-serve）
- 按 stable/beta/experimental 标注方法成熟度并记录实现偏差与测量口径

## 适用场景

- 在 16–24 GB 统一内存的 Mac 上运行更长上下文的本地 LLM
- 为本地 OpenAI 兼容客户端提供带压缩缓存的推理服务
- 对 KV-cache 压缩方法做可复现的吞吐与质量基准对比

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L31: **VeloxQuant-MLX replaces the KV cache used by an `mlx_lm` model with a configurable compressed cache.** It provide
> L43: |**Integration**|`mlx_lm`, MLX-VLM, local OpenAI-compatible inference server, CLI, and control panel|

## 星数曲线

```mermaid
xychart-beta
    title "rajveer43/VeloxQuant-MLX 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-07"]
    y-axis "stars" 31 --> 38
    line [32, 35, 36, 37, 37]
```

2026-11-07 32 → 2026-12-07 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `cdfb364419df` · [字段定义](../../DATASET.md)*
