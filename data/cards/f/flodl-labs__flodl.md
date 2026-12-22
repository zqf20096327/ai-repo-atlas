# flodl-labs/flodl

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**基于 libtorch 的 Rust 深度学习框架，无 Python 依赖**

floDl 是构建在 libtorch 之上的 Rust 深度学习框架，复用与 PyTorch 相同的 GPU kernel，提供流式 Graph Builder（split/merge、gate/switch 路由、条件循环）、点路径寻址的层级图组合、子图检查点与声明式冻结训练阶段；内置 Trainer 三档训练控制（bypass/cooperative/managed）、多 GPU DDP、带 SSE 实时仪表盘的训练监控及趋势查询（slope/converged 等判定）。面向熟悉 PyTorch 的 Rust 开发者与研究者，提供迁移指南与脚手架 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 libtorch，与 PyTorch 共享同名概念与 GPU kernel，附迁移指南
- 流式 Graph Builder 支持 split/merge、路由、按样本停止的条件循环
- 层级图树：点路径寻址子图、独立训练组件、声明式 freeze/thaw
- 内置训练监控：SSE 实时仪表盘、JSONL 记录树、趋势查询 API

## 适用场景

- 用 Rust 而非 Python 构建与训练神经网络
- 分层组合子模型并按阶段冻结/解冻训练
- 多 GPU/多主机训练时监控各层级 loss 与资源占用
- 对训练收敛趋势做程序化判断（如早停）

## 场景标签

 · 领域:机器学习/深度学习框架

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L125: For framework-managed training (same code on CPU, single GPU, multi-GPU),
> L41: ## If You Know PyTorch, You Know floDl

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-22"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-23 63 → 2026-12-22 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `154c8fc56406` · [字段定义](../../DATASET.md)*
