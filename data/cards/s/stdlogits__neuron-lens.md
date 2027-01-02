# stdlogits/neuron-lens

⭐ 135 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 组织维护 · 中文 README

**面向可解释性研究者读取 Qwen3/Gemma 等模型神经元与注意力头的目录**

对多个开源模型家族（Qwen3、Qwen3.5、Gemma 4、OLMo 3、Pythia 等）的每个 MLP 神经元与注意力头建立公开目录：通过权重上的 R-lens/S-lens 雅可比透镜、15M token 真实文本上的激活统计、以及逐 token 的驱动归因三种方式读取每个单元。产物包括逐家族的透镜仓库、含 units.parquet 与电路图的数据集、neuron-lens.com 浏览站点，以及供 AI 助手接入的 MCP 服务器；自动标签由 Claude Haiku 生成。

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

- 三种读取方式：雅可比透镜（R/S-lens）、15M token 激活统计、精确 token 驱动归因
- 覆盖 9 个模型家族，Qwen3-8B 含 442,368 神经元与 1,152 头
- 提供 MCP 服务器（https://neuron-lens.com/mcp）供 AI 助手查询目录
- 目录含单元间电路图、倒排 token 索引与文字标签

## 适用场景

- 查找某个神经元或注意力头的功能含义
- 定位承载某概念或行为的单元集合
- 对神经元进行自动标注
- 将同一透镜流程运行到其他模型上

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: What does each part of a large language model do? This project reads every MLP neuron and every attention head of
> L11: v4.0 catalog, the lenses that produced it, and measurements of how far each way of reading goes.
> L31: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 114 --> 135
    line [115, 116, 124, 125, 126, 128, 129, 130, 131, 132, 133, 134, 134]
```

2026-12-04 115 → 2027-01-02 134（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `742f05f47bef` · [字段定义](../../DATASET.md)*
