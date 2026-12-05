# stdlogits/neuron-lens

⭐ 115 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 个人维护

**Qwen3/Gemma4 每个神经元与注意力头的机制可解释性目录**

对 Qwen3-8B 与 Gemma 4 12B（及其余 Qwen3 规模、Pythia、OLMo 3）的每个 MLP 神经元和注意力头进行三路读取：仅从权重经 R-lens/S-lens 两种 Jacobian 透镜、15M token 的激活统计、以及逐 token 的精确驱动测量；Gemma 4 另含图像与声音读取。产出公开目录、透镜工具（stdlogits/rs-lenses）、findings 文档与网站，并支持经 MCP 服务器在 AI 助手中查询。透镜拟合在单张 H100 上每文档 11-16 秒。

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

- 884 万+神经元条目按 +/− 极性组织，含 reads/acts/drivers/labels 等表
- R-lens/S-lens 仅从权重读取，无需运行模型
- MCP 服务器（neuron-lens.com/mcp）供 AI 助手接入
- 按深度给出 reading plan（sensory/association/workspace/motor 四段）

## 适用场景

- 查某个神经元或注意力头对哪些 token/概念做出响应
- 为某个概念或行为定位背后的模型内部单元
- 把同一透镜管线跑在其他开源模型上

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: public catalog, the lenses that produced it, and measurements of how far each way of reading goes.
> L19: - **Catalog:** `stdlogits/neuron-lens`: every neuron's and
> L23: - **Browse it:** neuron-lens.com, or from an AI assistant through its MCP server,

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 15 --> 124
    line [24, 28, 44, 45, 47, 51, 52, 53, 54, 57, 59, 60, 61, 100, 105, 107, 109, 112, 115, 115]
```

2026-11-01 24 → 2026-12-05 115（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `3e9614ed5378` · [字段定义](../../DATASET.md)*
