# stdlogits/neuron-lens

⭐ 126 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 个人维护

**Qwen3/Gemma 等模型全部神经元与注意力头的可解释性目录**

该项目通过三种方式读取多个开源模型族的每个 MLP 神经元与注意力头：仅从权重经 R/S 两种 Jacobian lens、基于 15M token 真实文本的激活统计、以及逐 token 的精确驱动测量。对 Qwen3-8B 与 Gemma 4 12B 做最深读取，产出按模型族组织的公开数据集（stdlogits/neuron-lens-<family>）与 lens 权重仓库，另提供网站浏览、MCP 服务器入口与方法文档。用户可用它查询单元含义、定位概念对应单元、自动标注神经元或在其他模型上复跑同一流程。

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

- 覆盖 Qwen3、Qwen3.5、Gemma 4、OLMo 3、Pythia 五个模型族的目录与 lens
- 三种读取方式：权重 lens、激活统计、精确 token 驱动
- 提供 MCP 服务器（https://neuron-lens.com/mcp）供 AI 助手接入
- 标签由 Claude Haiku 5.5 生成；Gemma 4 另有图像与声音的 S-lens

## 适用场景

- 查找某个概念或行为背后的神经元和注意力头
- 不动模型、直接从权重读取一个方向
- 自动为神经元生成文字标签
- 在自己的模型上复跑同一可解释性流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: What does each part of a large language model do? This project reads every MLP neuron and every attention head of
> L9: see what changes with size, architecture and training. The result is a public catalog, the lenses that produced it, 
> L24: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 18 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 45 --> 133
    line [52, 53, 54, 57, 59, 60, 61, 100, 105, 107, 109, 112, 115, 116, 124, 125, 126, 126]
```

2026-11-15 52 → 2026-12-14 126（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0a6dcdb9c607` · [字段定义](../../DATASET.md)*
