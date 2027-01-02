# FareedKhan-dev/thirty-agents

⭐ 117 · Jupyter Notebook · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/FareedKhan-dev/thirty-agents) · [官网](https://medium.com/@fareedkhandev/30-ai-agents-every-ai-engineer-must-build-ad3c4eff6407) · 个人维护

**30 种 agent 架构课程：每种都对比最简设计的实测结果**

以 Notebook 为主体的 agent 架构教学项目：将 30 种架构（意图路由、prompt 链、并行 worker、RAG、人审网关、定时监控等）逐一在对应的生产问题上构建，并与同模型同数据下的最简设计对比运行，记录正确率、请求次数与成本（共 7,047 次调用、$8.11）。全部回答缓存于 runs/cache/，重放无需任何模型调用；仓库含 640 格 notebook、agents30 包（每架构一个模块）与 194 个离线测试。附作者的 Medium 文章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 种架构逐一与最简设计在同模型同数据下对比实测
- 全部回答已缓存，重放课程零模型调用（约 6 分钟）
- agents30 包每架构一个模块，配 194 个离线测试
- 每章数据集附来源、许可与 sha256 清单

## 适用场景

- 学习各种 agent 架构的实现方式与适用场景
- 在选型时参考架构与简单方案的成本对比数据
- 以缓存重放方式免费复现整门课程的输出

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L44: |**The course**|one notebook of 640 cells with every output, built from `notebook/sections/`|
> L33: cost. It goes with my Medium post *Building 30 AI Agents and Testing Each Against a Simple Design*, which walks

## 星数曲线

```mermaid
xychart-beta
    title "FareedKhan-dev/thirty-agents 星数(近 25 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 126
    line [7, 8, 22, 29, 31, 35, 46, 49, 57, 58, 65, 71, 77, 81, 84, 86, 89, 92, 94, 96, 101, 111, 114, 116, 116]
```

2026-12-06 7 → 2027-01-02 116（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `904abb4add7f` · [字段定义](../../DATASET.md)*
