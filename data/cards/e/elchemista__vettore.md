# elchemista/vettore

⭐ 26 · Elixir · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/elchemista/vettore) · [官网](https://hex.pm/packages/vettore) · 个人维护

**Elixir 开发者的向量检索工具库，数据存 ETS、Rust 加速**

面向 Elixir 系统的向量工具库：以 ETS 为规范存储、Rust NIF 仅加速计算。提供精确扁平检索、原生 HNSW 近似检索、Matryoshka 漏斗检索、二值量化候选检索、混合检索管线、ColBERT 式多向量后交互及 MUVERA 式降维编码，支持元数据过滤与快照。维度不限于 384/768，可选通过 wgpu 使用 GPU 执行。以 Hex 包发布，需在 mix.exs 中添加依赖。集合生命周期归属创建进程，进程退出即回收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ETS 为规范存储，记录可从 Elixir 直接查看与检查
- 多种检索路径：flat/HNSW/funnel/quantized/hybrid/multi-vector
- 可选 wgpu GPU 执行，GPU top-k 上限 64
- 支持 list、f32 二进制、Nx 张量的向量转换与均值池化

## 适用场景

- 在 Elixir 应用中为 RAG 构建向量检索层
- 对中等规模集合做 HNSW 近似检索与精确重排
- ColBERT 式 token 级多向量检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L20: Vettore is a small vector toolkit for Elixir that keeps your data in ETS and
> L21: uses Rust only where it helps: SIMD/GPU distance kernels, normalization, HNSW
> L49: - ETS-backed collections

## 星数曲线

```mermaid
xychart-beta
    title "elchemista/vettore 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `573705bbd869` · [字段定义](../../DATASET.md)*
