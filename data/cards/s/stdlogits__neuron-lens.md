# stdlogits/neuron-lens

⭐ 129 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 个人维护

**Qwen3/Gemma 等模型每个神经元与注意力头的机制可解释性目录**

该项目从权重、激活统计与精确 token 驱动三个角度，对 Qwen3、Qwen3.5、Gemma 4、OLMo 3、Olmicro、Olmo Hybrid 与 Pythia 各模型族的全部 MLP 神经元和注意力头进行读取，生成按模型族组织的公开数据集目录，并提供 R-lens/S-lens 两种 Jacobian 透镜的模型仓库。用户可查询单个神经元/头的作用、定位概念对应的单元、自动打标签，或把同一流水线运行到其他模型；目录可通过网站浏览或经 MCP 服务器接入 AI 助手。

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

- 覆盖 Qwen3-8B（442,368 神经元/1,152 头）与 Gemma 4 12B（737,280 神经元/768 头）等 7 个模型族
- 三种读取方式：权重（R/S-lens）、15M token 激活统计、精确 token 驱动
- 每个模型族一个数据集目录（stdlogits/neuron-lens-<family>）与透镜仓库（rs-lenses-<family>）
- 提供 MCP 服务器 https://neuron-lens.com/mcp 供 AI 助手访问

## 适用场景

- 查询某个神经元或注意力头在模型中做什么
- 为某概念或行为找到背后的神经元单元
- 不运行模型、直接从权重读取一个方向
- 将同一读取流水线运行到其他开源模型上

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: see what changes with size, architecture and training. The result is a public catalog, the lenses that produced it, 
> L26: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:
> L39: - **Browse it:** neuron-lens.com, or from an AI assistant through its MCP server,

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 52 --> 136
    line [59, 60, 61, 100, 105, 107, 109, 112, 115, 116, 124, 125, 126, 128, 129, 129]
```

2026-11-21 59 → 2026-12-20 129（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `07b871ffbb06` · [字段定义](../../DATASET.md)*
