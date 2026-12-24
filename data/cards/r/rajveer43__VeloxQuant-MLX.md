# rajveer43/VeloxQuant-MLX

⭐ 39 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rajveer43/VeloxQuant-MLX) · [官网](https://veloxquant.dev/) · 个人维护

**为 Apple Silicon 压缩 MLX 模型 KV cache，跑更长上下文**

针对 Apple MLX 推理的 KV cache 量化与压缩库：以 KVCacheConfig API 将 mlx_lm 模型的 KV cache 替换为可配置的压缩实现，收录 43 种来自已发表研究的方法，分为量化、token 驱逐/合并与混合三族，关键路径含 Metal GPU kernel。支持通过本地控制面板与 veloxquant serve 提供兼容 OpenAI 的推理服务，也可经 MLX-VLM 服务视觉语言模型。限制：压缩比不等于常驻内存下降，部分方法吞吐可能下降；平台限 Apple Silicon M1+，Python 3.10+。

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

- 43 种研究改编方法（量化 20、驱逐/合并 16、混合 7），单一 KVCacheConfig API 切换
- 关键路径使用 JIT 编译的 Metal GPU kernel
- 本地 Web 控制面板驱动 OpenAI 兼容推理服务
- 方法带 stable/beta/experimental 成熟度标签与内置推荐器

## 适用场景

- 在 16–24 GB 统一内存的 Mac 上运行更长上下文的本地模型
- 为 mlx_lm/MLX-VLM 模型替换压缩 KV cache 降低显存占用
- 在本地起 OpenAI 兼容服务供 Claude Code、Cursor 或 OpenAI SDK 客户端连接
- 对比各 KV 压缩方法在同进程下的吞吐与质量

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L32: **VeloxQuant-MLX replaces the KV cache used by an `mlx_lm` model with a configurable compressed cache.** It provide
> L44: |**Integration**|`mlx_lm`, MLX-VLM, local OpenAI-compatible inference server, CLI, and control panel|
> L89: The cache is selected through `KVCacheConfig`; the model continues to use the `mlx_lm` generation interface.

## 星数曲线

```mermaid
xychart-beta
    title "rajveer43/VeloxQuant-MLX 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-13", "2026-12-18", "2026-12-24"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-25 36 → 2026-12-24 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ff4defa43b4f` · [字段定义](../../DATASET.md)*
