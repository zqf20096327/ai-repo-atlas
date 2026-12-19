# rajveer43/VeloxQuant-MLX

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rajveer43/VeloxQuant-MLX) · [官网](https://veloxquant.dev/) · 个人维护

**给 Apple Silicon 上 MLX 模型压缩 KV cache，跑更长上下文**

面向 Apple Silicon 的 KV-cache 量化与压缩库：用 KVCacheConfig 替换 mlx_lm 模型的默认 KV cache，聚合 43 种改编自已发表论文的方法（量化 20、令牌淘汰/合并 16、混合 7），关键路径含 JIT 编译的 Metal GPU 内核。集成 mlx_lm、MLX-VLM、本地 OpenAI 兼容推理服务器、CLI 与本地控制面板（veloxquant panel 启动 Web UI 并驱动 serve）。要求 M1+、Python ≥3.10、MLX ≥0.18；README 明确说明部分压缩比仅描述编码表示而非常驻内存下降。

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

- 43 种基于研究的方法，统一 KVCacheConfig API 切换
- Metal JIT 内核加速关键路径（quantize_vq 延迟 228ms→15.6ms）
- 本地 Web 控制面板驱动 OpenAI 兼容推理服务器
- 经 12 个模型家族验证，含 Llama/Mistral/Qwen/Phi/Gemma/Falcon

## 适用场景

- 在 16-24GB 统一内存的 Mac 上运行长上下文推理
- 为 mlx_lm/MLX-VLM 模型更换压缩 KV cache 后端
- 通过本地面板选模型与方法并起 OpenAI 兼容服务
- 对比多种 KV-cache 压缩方法在自用模型上的吞吐与质量

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L32: **VeloxQuant-MLX replaces the KV cache used by an `mlx_lm` model with a configurable compressed cache.** It provide
> L44: |**Integration**|`mlx_lm`, MLX-VLM, local OpenAI-compatible inference server, CLI, and control panel|
> L69: pip install VeloxQuant-MLX

## 星数曲线

```mermaid
xychart-beta
    title "rajveer43/VeloxQuant-MLX 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-20 36 → 2026-12-19 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f500facb949a` · [字段定义](../../DATASET.md)*
