# flodl-labs/flodl

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**基于 libtorch 的 Rust 深度学习训练框架**

floDl 是构建在 libtorch 之上的 Rust 深度学习框架，使用与 PyTorch 相同的 GPU kernel，概念与 API 名称对齐 PyTorch（Linear/GELU/Trainer 等），以 fluent 图构建器描述网络结构，支持 split/merge、条件循环、软/硬路由等组合方式。提供 Trainer 封装的统一训练循环（CPU/单卡/多卡同一代码）、DDP 多卡多机训练、分层子图组合与声明式冻结/解冻、训练监控 Web 面板与趋势查询。通过 fdl CLI 或 Docker 安装，无需 Rust 环境即可起步；提供 flodl-hf 对接 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 libtorch 的 Rust 原生深度学习框架，与 PyTorch 共享 GPU kernel
- fluent 图构建器：split/merge、loop_body、gate/switch 等组合原语
- Trainer 统一 CPU/单卡/多卡训练，DDP 多卡多机，支持 bf16/f16 混合精度
- 训练监控：SSE 实时 Web 面板、JSONL 记录树、趋势查询与 CSV/SVG 导出

## 适用场景

- 用 Rust 替代 Python/PyTorch 编写训练代码
- 多 GPU/多机分布式训练（NCCL）
- 子模块独立训练后组合进更大模型并按路径冻结

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L6: Same GPU kernels as PyTorch. No Python. No GIL. No GC. Just Rust.
> L127: For framework-managed training (same code on CPU, single GPU, multi-GPU),

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-16", "2026-12-17"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-18 63 → 2026-12-17 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3073d9228b9f` · [字段定义](../../DATASET.md)*
