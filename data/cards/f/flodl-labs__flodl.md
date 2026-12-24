# flodl-labs/flodl

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**Rust 原生深度学习框架：无 Python 训练神经网络**

基于 libtorch 的 Rust 深度学习框架，复用 PyTorch 的 GPU kernel，以流式 Graph Builder 描述架构（split/merge、条件循环、路由），支持图嵌套、点路径寻址子图、声明式冻结训练阶段与子图 checkpoint。训练侧提供统一 Trainer（CPU/单卡/多卡同代码）、Ddp 封装、内建监控与 SSE 实时 dashboard，指标可持久化并支持趋势查询。面向熟悉 PyTorch 的 Rust 开发者，提供迁移指南；CLI 路径无需 Rust 环境，Windows 需 WSL2。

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

- 流式 Graph Builder 与可嵌套 Graph Tree，支持点路径冻结/训练子图
- 统一 Trainer 在 CPU/单卡/多卡运行同一训练代码
- 内建训练监控与 SSE 实时 dashboard，支持 CSV/HTML 导出
- CLI 脚本自动检测硬件并下载对应 libtorch 变体

## 适用场景

- 在 Rust 项目中训练神经网络而无需 Python
- 渐进式组合与分别训练模型组件后再组装
- 多 GPU/多主机训练时集中查看各层级指标

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L6: Same GPU kernels as PyTorch. No Python. No GIL. No GC. Just Rust.
> L94: **Native** - Rust 1.90+ (1.95+ for `flodl-hf`) and libtorch:

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-25 63 → 2026-12-24 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `839bcb063a4b` · [字段定义](../../DATASET.md)*
