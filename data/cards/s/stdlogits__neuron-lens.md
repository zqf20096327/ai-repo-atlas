# stdlogits/neuron-lens

⭐ 129 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 个人维护

**Qwen3/Gemma 等模型全部神经元与注意力头的公开解读目录**

对多个开源模型家族的每个 MLP 神经元与注意力头从三个侧面进行读取：仅从权重经 R-lens 与 S-lens 两种雅可比透镜、从 15M token 真实文本上的激活统计、以及从精确 token 驱动源。对 Qwen3-8B 与 Gemma 4 12B 逐神经元编目，其余 Qwen3/Qwen3.5/OLMo 3/Olmicro/Pythia 等走同一流程。产物包括按家族发布的透镜模型仓库、数据集目录、可浏览网站与 MCP 服务器；标签由 Claude Haiku 5.5 生成。拟合在单张 H100 上进行。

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

- 每个神经元/注意力头有三侧读取：权重透镜、激活统计、精确 token 驱动源
- R-lens 与 S-lens 两种基于雅可比的权重读取方法
- 提供网站 neuron-lens.com 与 MCP 服务器供 AI 助手查询
- 覆盖 Qwen3、Qwen3.5、Gemma 4、OLMo 3、Olmicro、Olmo Hybrid、Pythia 七个家族

## 适用场景

- 查找某个神经元或注意力头的功能
- 定位支撑某概念或行为的模型内部单元
- 不运行模型、直接从权重读取方向
- 将同一流程迁移到其他模型上运行

## 场景标签

 · 领域:AI 可解释性研究

## 证据(README 行号)

> L3: What does each part of a large language model do? This project reads every MLP neuron and every attention head of
> L9: see what changes with size, architecture and training. The result is a public catalog, the lenses that produced it, 
> L26: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 54 --> 135
    line [60, 61, 100, 105, 107, 109, 112, 115, 116, 124, 125, 126, 128, 129, 129]
```

2026-11-24 60 → 2026-12-23 129（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e6222a4e447c` · [字段定义](../../DATASET.md)*
