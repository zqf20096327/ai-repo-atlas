# stdlogits/neuron-lens

⭐ 129 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/stdlogits/neuron-lens) · [官网](https://neuron-lens.com) · 个人维护

**Qwen3/Gemma 等模型全部神经元与注意力头的可解释性目录**

通过 R-lens 与 S-lens 两种 Jacobian 读法、激活统计与精确 token 驱动三种方式，逐个读取 Qwen3-8B、Gemma 4 12B 等开放模型的每个 MLP 神经元和注意力头，产出公开目录数据集（stdlogits/neuron-lens-<family>）与镜片权重仓库（stdlogits/rs-lenses-<family>），覆盖 Qwen3/3.5、OLMo 3、Olmicro、Pythia 等 7 个家族。可通过 neuron-lens.com 浏览，或经 MCP 服务器接入 AI 助手查询；镜片拟合在单张 H100 上进行。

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

- 逐个编目 Qwen3-8B 的 442,368 个神经元（含正负 pole）与 1,152 个头
- 提供 R-lens/S-lens 镜片仓库与逐家族目录数据集
- Gemma 4 的 S-lens 另在图像（COCO）与声音（ESC-50）上拟合
- 经 MCP 服务器（neuron-lens.com/mcp）供 AI 助手直接查询

## 适用场景

- 查询某个神经元或注意力头响应什么、输出什么
- 定位承载某概念或行为的神经元单位
- 在不运行模型的情况下从权重读取方向
- 把同一套流水线应用到其他模型上

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: What does each part of a large language model do? This project reads every MLP neuron and every attention head of
> L9: see what changes with size, architecture and training. The result is a public catalog, the lenses that produced it, 
> L26: - **Catalog:** a dataset per family, `stdlogits/neuron-lens-<family>`:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 50 --> 136
    line [57, 59, 60, 61, 100, 105, 107, 109, 112, 115, 116, 124, 125, 126, 128, 129, 129]
```

2026-11-20 57 → 2026-12-19 129（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `78eee89b0113` · [字段定义](../../DATASET.md)*
