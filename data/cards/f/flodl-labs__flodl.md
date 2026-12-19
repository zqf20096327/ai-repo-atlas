# flodl-labs/flodl

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/flodl-labs/flodl) · [官网](https://flodl.dev) · 组织维护

**面向 Rust 开发者的 libtorch 深度学习训练框架**

构建在 libtorch 上的 Rust 深度学习框架，提供与 PyTorch 对应的概念与算子，用户以链式 Graph Builder 描述网络结构，支持子图嵌套、点路径寻址、按路径冻结/解冻子树与子图 checkpoint。Trainer 封装训练循环，提供三级 DDP 控制、bf16/f16 混合精度、CPU/CUDA/ROCm/Apple GPU 设备与多机多卡支持，内置 SSE 实时训练仪表盘、趋势查询与 JSONL 指标记录。通过 CLI 脚本安装，无需 Rust 环境即可初始化项目；原生路径需 Rust 1.90+ 与 libtorch。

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

- Graph Builder 链式构图，支持 split/merge、循环、路由与跨调用前向引用
- Graph Tree 点路径寻址：按路径冻结子树、子图 checkpoint、指标自动上卷
- Trainer 三级 DDP 控制（bypass/cooperative/managed）与混合精度训练
- 内置 SSE 实时仪表盘、趋势查询（slope/stalled/converged）与 CSV 导出

## 适用场景

- 用 Rust 而非 Python 编写和训练深度学习模型
- 把独立训练的子模块组合进更大的架构并分阶段训练
- 多 GPU/多主机训练时集中查看各级 loss 与资源曲线

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A Rust-native deep learning framework built on libtorch.
> L43: ## If You Know PyTorch, You Know floDl
> L96: **Native** - Rust 1.90+ (1.95+ for `flodl-hf`) and libtorch:

## 星数曲线

```mermaid
xychart-beta
    title "flodl-labs/flodl 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-16", "2026-12-19"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-20 63 → 2026-12-19 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ee1dbed213b0` · [字段定义](../../DATASET.md)*
