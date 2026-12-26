# NVIDIA/local-ai-inference-recipes

⭐ 49 · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/local-ai-inference-recipes) · [官网](https://nvidia.github.io/local-ai-inference-recipes/) · 组织维护

**NVIDIA 本地硬件上运行模型推理的配方集**

面向在 NVIDIA 本地硬件上运行模型推理的用户，收录一系列配方：每条配方给出确切的模型检查点、推理后端与推荐设置。仓库提供 recommended_catalog.json 精选清单，按后端与操作系统分组；容器配方需先完成容器前置条件。使用流程覆盖选择模型与硬件配置、设置环境变量（如 HF token）、运行 setup 与 launch 命令、用示例客户端测试端点。不接受外部贡献（无 PR），仅接受 issue 反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条配方含模型检查点、推理后端与推荐设置
- recommended_catalog.json 精选清单按后端与操作系统分组
- 提供配方运行的七步使用流程与示例客户端

## 适用场景

- 在我的 NVIDIA 本地硬件上按推荐设置运行指定模型
- 按操作系统与后端挑选合适的推理配方
- 通过示例客户端测试本地推理端点

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains recommended recipes for running models on NVIDIA local hardware. Each recipe contains the e
> L24: `recommended_catalog.json` lists a curated set of standout recipes, grouped by backend and operating system.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/local-ai-inference-recipes 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 32 --> 50
    line [33, 34, 36, 37, 38, 39, 41, 42, 43, 45, 46, 47, 48, 49, 49]
```

2026-11-27 33 → 2026-12-26 49（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `979be322eb2f` · [字段定义](../../DATASET.md)*
