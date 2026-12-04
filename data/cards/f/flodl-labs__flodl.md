# flodl-labs/flodl

⭐ 63 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**面向 Rust 开发者的 libtorch 深度学习训练框架**

基于 libtorch 的 Rust 深度学习框架，提供流式 Graph Builder 描述模型结构、标签路径寻址的层级子图组合、子图检查点与按路径冻结的训练阶段控制。Trainer 统一管理 CPU/单卡/多卡训练，内置训练监控、SSE 实时 dashboard 与趋势查询。提供 CLI 脚本自动下载 libtorch 并脚手架项目，也可通过 cargo 作为库使用；Windows 需在 WSL2 内运行，ROCm 仅限 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FlowBuilder 流式构图：split/merge、循环、gate/switch 路由等可组合结构
- Graph Tree 点分路径寻址：子图检查点、按路径冻结、跨边界指标上报
- Trainer 三种层级（bypass/cooperative/managed）与 CPU/多卡统一代码路径
- 内置训练监控与 SSE dashboard，支持导出 HTML/CSV

## 适用场景

- 用 Rust 编写和训练神经网络而不引入 Python
- 把独立训练的子模块组合成更大的模型并分阶段微调
- 多 GPU/多主机训练时查看分层聚合的实时监控面板

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L96: **Native** - Rust 1.90+ (1.95+ for `flodl-hf`) and libtorch:
> L100: cargo add flodl && cargo build

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-01 63 → 2026-12-04 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5b13651cd027` · [字段定义](../../DATASET.md)*
