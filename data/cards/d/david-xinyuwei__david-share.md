# david-xinyuwei/david-share

⭐ 449 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/david-xinyuwei/david-share) · 个人维护 · 中文 README

**Azure 上的 AI Agents 与深度学习实践项目、基准与讲解合集**

微软工程师 Xinyu Wei（魏新宇）的个人实践仓库，按四个领域组织：在 Microsoft Foundry 与 Azure 上构建与运维 agents、微调与推理优化（vLLM/SGLang/投机解码/KV cache）、精度与量化（FP8/FP4）、NVIDIA 与 AMD GPU 选型基准，以及多模态模型。每个文件夹为自带 README 的独立项目，多数含脚本、原始结果与 CI 校验；已过时项目归档保留链接。仓库超过 3 GB，提供 sparse-checkout 按目录拉取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个领域的独立项目集合：AI Agents、深度学习、算法讲解、多模态
- 涵盖 Microsoft Foundry agents 部署、A2A 调用、沙箱冷启动等实测
- GPU 基准覆盖 NVIDIA（H100/H200）与 AMD（MI300X）
- 两本书（Edge-Side AI、LLM）的配套代码

## 适用场景

- 查找在 Azure/Foundry 上部署和运维 agents 的可复现项目
- 参考 LLM 推理优化与量化的实验数据和脚本
- 为 GPU 选型查找 NVIDIA/AMD 基准结果

## 场景标签

`微调` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: **Hands-on projects on building AI agents and on training, serving and measuring the models behind them, mostly on A
> L16: Each folder is a self-contained project with its own README. Many recent projects also include the scripts, raw res
> L45: |🔬 DL Algorithm Insights|One algorithm or systems topic per folder, explained in depth with experiments|

## 星数曲线

```mermaid
xychart-beta
    title "david-xinyuwei/david-share 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-04", "2026-12-05"]
    y-axis "stars" 448 --> 452
    line [450, 451, 450, 449, 450, 449, 449]
```

2026-11-14 450 → 2026-12-05 449（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5268cd30ffe4` · [字段定义](../../DATASET.md)*
