# AlbertCodex/meb-e8-kv

⭐ 5 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/AlbertCodex/meb-e8-kv) · [官网](https://doi.org/10.5281/zenodo.24950594) · 个人维护

**面向开发者的 LLM KV 缓存压缩与块剪枝推理加速库**

以 Python 库形式提供的 KV-cache 压缩实现：8D E8 格点量化加 v1.1 双模式 MEB 块门控（Mode-A 认证剪枝回退精确执行、Mode-B Top-K 跳块），宣称免校准数据、适用于 Dense/MoE/GQA/MLA 架构与 1.4-bit 至 BF16 权重精度。提供两函数 API（compress/attention_decode）与可直接替换的 HuggingFace DynamicCache 类，附带 Colab 演示、基准脚本与 sm_75–sm_90 CUDA JIT 内核，另有纯 NumPy CPU 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两函数 API 可接入 PyTorch/NumPy/vLLM/SGLang 解码循环
- Drop-in 替换 HuggingFace transformers 的 DynamicCache
- CUDA JIT 内核自动检测 sm_75–sm_90 计算能力编译
- 提供 Colab T4 一键基准复现脚本与 CPU 冒烟模式

## 适用场景

- 长上下文推理时压缩 KV 缓存以降低显存占用
- 在 HuggingFace generate 流程中替换缓存实现
- 在 T4/4060 等卡上复现解码延迟基准

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **Data-free 8D `E8` lattice KV-cache compression + dual-mode Minimum Enclosing Ball (MEB) block pruning (`sm_75`–`s
> L39: Drop into any PyTorch, NumPy, vLLM, or SGLang decode loop in two calls. Accepts `[H_kv, S, D]` or `[B, H_kv, S, D]`
> L48: ### 2. Drop-in HuggingFace `transformers` Cache

## 星数曲线

```mermaid
xychart-beta
    title "AlbertCodex/meb-e8-kv 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `007af1b27c4d` · [字段定义](../../DATASET.md)*
