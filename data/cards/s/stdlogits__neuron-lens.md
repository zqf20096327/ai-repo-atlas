# stdlogits/neuron-lens

⭐ 115 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 组织维护

**Qwen3-8B 与 Gemma 4 12B 全部神经元与注意力头的可解释性目录**

通过对模型权重施加两种 Jacobian 透镜（R-lens 与 S-lens），结合 15M token 真实文本上的激活统计与精确 token 驱动测量，为 Qwen3-8B（442,368 神经元、1,152 头）与 Gemma 4 12B（737,280 神经元、768 头）的每个单元生成条目，含 reads/acts/drivers/sources/labels 表；Gemma 4 另有图像与声音读取，Pythia、OLMo 3 7B 及 Qwen3 全系亦被编目。产出为公开目录（neuron-lens.com）、透镜权重仓库与 findings/design 文档。透镜拟合在单张 H100 上每文档 11-16 秒，目录浏览通过网站进行。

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

- 三种读取途径：权重透镜、15M 位置激活统计、精确 token 驱动
- R-lens/S-lens 权重覆盖 Qwen3 0.6B-14B、Gemma 4 12B（文本/图像/声音）、Pythia、OLMo 3
- 每模型提供分层深度带的 reading plan 与发现文档
- 标签由 Claude Haiku 以文字生成

## 适用场景

- 查询 Qwen3/Gemma 4 某个神经元或注意力头对哪些 token 放电、写向什么概念
- 研究 logit lens 之后的 Jacobian 透镜方法并复现拟合
- 比较大模型不同规模下神经元目录的差异

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: public catalog, the lenses that produced it, and measurements of how far each way of reading goes.
> L14: - **Catalog:** `stdlogits/neuron-lens`: every neuron's and
> L93: Every neuron has a `+` and a `−` pole, so the catalog has 884,736 neuron entries and 1,152 heads for Qwen3-8B, and

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 15 --> 124
    line [24, 28, 44, 45, 47, 51, 52, 53, 54, 57, 59, 60, 61, 100, 105, 107, 109, 112, 115, 115]
```

2026-11-01 24 → 2026-12-03 115（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `5e4fdc2e5c71` · [字段定义](../../DATASET.md)*
