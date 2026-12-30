# stdlogits/neuron-lens

⭐ 133 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 组织维护 · 中文 README

**Qwen3/Gemma 等模型全部神经元与注意力头的可解释性目录**

通过 R-lens 与 S-lens 两种 Jacobian 透镜从权重读取、15M token 激活统计、精确 token 驱动三种方式，编录 Qwen3-8B（442,368 神经元/1,152 头）与 Gemma 4 12B（737,280 神经元/768 头）等 7 个模型家族的每个 MLP 神经元与注意力头。产物包括按家族发布的透镜模型仓库、数据集目录、neuron-lens.com 浏览站点与 MCP 服务器；标签由 Claude Haiku 生成。拟合在单张 H100 上进行，每文档每透镜 11-16 秒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种读取途径：权重 Jacobian 透镜、15M token 激活统计、精确 token 驱动
- 覆盖 7 个模型家族，含 OLMo 3 后训练检查点与 Pythia 规模对比
- 提供每家族的透镜模型仓库与数据集目录（stdlogits/rs-lenses-*、neuron-lens-*）
- 站点附带 MCP 服务器，可从 AI 助手访问目录

## 适用场景

- 查询某个神经元或注意力头做什么
- 自动为神经元生成文字标签
- 不从权重运行模型即读取方向
- 将同一流水线应用到其他模型

## 场景标签

 · 领域:AI 可解释性研究

## 证据(README 行号)

> L3: What does each part of a large language model do? This project reads every MLP neuron and every attention head of
> L9: see what changes with size, architecture and training. The result is a public catalog, the lenses that produced it, 
> L26: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 110 --> 135
    line [112, 115, 116, 124, 125, 126, 128, 129, 130, 131, 132, 133]
```

2026-12-01 112 → 2026-12-30 133（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f72bcb77ceb9` · [字段定义](../../DATASET.md)*
