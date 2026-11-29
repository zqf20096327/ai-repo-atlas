# david-xinyuwei/david-share

⭐ 450 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/david-xinyuwei/david-share) · 个人维护 · 中文 README

**Azure 上的 AI agent 构建与深度学习实验代码集**

微软工程师 Xinyu Wei（魏新宇）的实践项目合集，按 AI Agents、Deep Learning、DL Algorithm Insights、Multimodal Models 及两本书的配套代码分区组织。每个文件夹为独立项目，含各自 README，部分附带脚本、原始结果与 CI 校验。内容覆盖在 Microsoft Foundry 与 Azure 上构建与托管 agent、模型 API 与网关基准测试、微调与强化学习、推理优化（vLLM、SGLang、投机解码、KV cache）、FP8/FP4 精度与量化、NVIDIA 与 AMD GPU 选型基准。仓库超过 3 GB，提供 git sparse-checkout 按需下载单个项目，大文件经 Git LFS 存储，MIT 许可。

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

- 按 AI Agents / Deep Learning / 多模态等分区，每文件夹为自含项目
- 含 GPU 选型与精度量化基准（NVIDIA H100/H200、AMD MI300X）
- 被取代的项目归档保留，链接持续有效
- git sparse-checkout 支持只下载单个项目文件夹

## 适用场景

- 在 Microsoft Foundry 上构建与托管 AI agent 时参考实现代码
- 对比 Azure GPU 上的推理优化与量化方案实测数据
- 查阅大模型微调、RL 与分布式训练的动手实验
- 配合作者的 LLM 与边缘 AI 书籍运行配套代码

## 场景标签

`模型评测` `多模态` `微调` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L7: **Hands-on projects on building AI agents and on training, serving and measuring the models behind them, mostly on A
> L16: Each folder is a self-contained project with its own README. Many recent projects also include the scripts, raw res
> L42: |🔬 DL Algorithm Insights|One algorithm or systems topic per folder, explained in depth with experiments|

## 星数曲线

```mermaid
xychart-beta
    title "david-xinyuwei/david-share 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-29"]
    y-axis "stars" 448 --> 452
    line [450, 451, 450, 449, 450, 450]
```

2026-11-14 450 → 2026-11-29 450（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `20697707ab3a` · [字段定义](../../DATASET.md)*
