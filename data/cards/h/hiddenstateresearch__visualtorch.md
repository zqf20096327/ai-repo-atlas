# hiddenstateresearch/visualtorch

⭐ 357 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hiddenstateresearch/visualtorch) · [官网](https://visualtorch.readthedocs.io/en) · 组织维护

**为 PyTorch 神经网络架构生成结构示意图的 Python 库**

VisualTorch 是用于可视化 Torch 神经网络架构的 Python 库，支持为 PyTorch Sequential 与自定义模型生成 flow、graph、LeNet 三种风格的结构图，渲染时可输出静态 PNG 或逐层展示的动画 GIF/APNG/WebP。其实现通过追踪一次真实前向传播来构建图，因此对含数据依赖控制流的模型只能展示被追踪分支；多输出张量层的节点尺寸基于第一个张量。另提供可选的 stdio MCP 服务器，支持从模型源码生成图。1.0 版本存在破坏性 API 变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 flow、graph、LeNet 三种架构图风格，适配 Sequential 与自定义模型
- 可输出动画 GIF/APNG/WebP 逐层展示模型结构
- 提供 client-neutral 的 stdio MCP 服务器，pip 安装 "visualtorch[mcp]" 即可启用
- 追踪式实现存在数据依赖控制流分支的限制

## 适用场景

- 为论文或文档生成 PyTorch 模型的架构示意图
- 教学场景中用逐层动画展示网络结构
- 通过 MCP 服务器让 agent 客户端生成模型结构图

## 场景标签

 · 领域:深度学习开发工具/可视化

## 证据(README 行号)

> L5: **VisualTorch** aims to help visualize Torch-based neural network architectures. It currently supports generating fl
> L43: VisualTorch includes an optional, client-neutral stdio MCP server for generating static PNG

## 星数曲线

```mermaid
xychart-beta
    title "hiddenstateresearch/visualtorch 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 350 --> 358
    line [351, 352, 354, 355, 356, 357, 357]
```

2026-11-24 351 → 2026-12-23 357（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0346f39bf038` · [字段定义](../../DATASET.md)*
