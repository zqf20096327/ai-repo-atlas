# flodl-labs/flodl

⭐ 63 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**Rust 原生深度学习框架，基于 libtorch 免 Python 训练模型**

基于 libtorch 的 Rust 深度学习框架，GPU 内核与 PyTorch 相同，提供流式 Graph Builder（split/merge、循环、路由等组合算子）、按点分路径寻址与子图冻结/检查点的层级组合、三级训练循环（bypass/cooperative/managed）、内建监控与 SSE 实时仪表盘。安装提供 CLI 脚本、Docker 一键初始化与 cargo 原生三条路径，支持 CPU、CUDA、ROCm 与 Apple Silicon（容器路径），Windows 经 WSL2 运行。面向 PyTorch 背景的 Rust 使用者，附迁移指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 Graph Builder 与图嵌套、子图检查点、声明式训练阶段
- 三级训练循环：bypass/cooperative/managed
- 内建训练监控与 SSE 实时仪表盘，支持多级下钻与回填
- CLI 可下载/切换 CPU/CUDA libtorch，并可作为独立 libtorch 管理器使用

## 适用场景

- 从 PyTorch 迁移到 Rust 生态训练深度学习模型
- 在多 GPU/多主机环境做分布式训练并统一监控
- 将独立训练的子模块组合进更大的架构并按阶段冻结训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L128: For framework-managed training (same code on CPU, single GPU, multi-GPU),
> L101: cargo add flodl && cargo build

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-10-28 63 → 2026-11-30 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2427fcabfd27` · [字段定义](../../DATASET.md)*
