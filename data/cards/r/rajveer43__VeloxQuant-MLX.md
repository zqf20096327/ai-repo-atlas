# rajveer43/VeloxQuant-MLX

⭐ 40 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rajveer43/VeloxQuant-MLX) · [官网](https://veloxquant.dev/) · 个人维护

**给 Apple Silicon 用户提供 KV-cache 量化压缩，降低长上下文内存占用**

基于 Apple MLX 的 KV-cache 量化与压缩库：将 `mlx_lm` 模型的 KV cache 替换为可配置的压缩缓存，通过单一 `KVCacheConfig` API 提供 43 种改编自已发表研究的方法，涵盖量化、token 驱逐/合并与混合三类；性能关键路径使用 Metal GPU 内核。要求 Apple Silicon M1+、Python ≥3.10、MLX ≥0.18。集成 `mlx_lm`、MLX-VLM、本地 OpenAI 兼容推理服务器、CLI 与本地 Web 控制面板。README 明确区分理论压缩比与实际驻留内存降低，并标注各方法的成熟度等级与研究改编局限。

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

- 43 种研究改编方法（量化 20 / 驱逐合并 16 / 混合 7），统一 KVCacheConfig API
- Metal GPU 内核加速量化关键路径（quantize_vq 延迟与峰值暂存内存数据见表）
- 本地 Web 控制面板与 OpenAI 兼容推理服务器（veloxquant panel / serve / vlm-serve）
- 在 12 个生产模型家族/配置上验证，含 Llama、Mistral、Qwen、Phi、Gemma、Falcon；通过 mlx-vlm 支持视觉语言模型

## 适用场景

- 在 16–24 GB 统一内存的 Mac 上运行更长上下文的本地 LLM
- 为 mlx_lm / MLX-VLM 推理替换可配置的压缩 KV cache
- 通过本地 OpenAI 兼容端点接入 Claude Code、Cursor、OpenAI SDK 等客户端
- 按目标（免校准小缓存 / 质量优先 / 驻留内存上限）选择方法并复现基准

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L32: **VeloxQuant-MLX replaces the KV cache used by an `mlx_lm` model with a configurable compressed cache.** It provide
> L44: |**Integration**|`mlx_lm`, MLX-VLM, local OpenAI-compatible inference server, CLI, and control panel|
> L71: pip install VeloxQuant-MLX

## 星数曲线

```mermaid
xychart-beta
    title "rajveer43/VeloxQuant-MLX 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-12-04 37 → 2027-01-02 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2e1ec43174fa` · [字段定义](../../DATASET.md)*
