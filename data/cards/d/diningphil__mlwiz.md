# diningphil/mlwiz

⭐ 16 · Python · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/diningphil/mlwiz) · 个人维护

**用两份 YAML 运行可复现机器学习实验的科研工具**

MLWiz 从数据配置与实验配置两份 YAML 出发，自动完成数据集准备、留出/嵌套交叉验证划分生成、超参搜索空间展开（网格/随机/贝叶斯），并用 Ray 在 CPU、GPU 或集群上并行运行模型选择与风险评估。结果按固定目录结构记录指标历史与检查点，可在本地仪表板中浏览，并从结果生成论文图表。支持断点续跑、实验进程管理，提供 Python 工具加载结果、过滤配置、写 LaTeX 表格与做显著性检验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两份 YAML 定义端到端实验流程（数据划分+超参搜索+风险评估）
- 通过 Ray 在 CPU、GPU 或集群并行运行实验
- 本地仪表板浏览运行状态与生成 Matplotlib 论文图表
- 支持 Ctrl-C 中断后从检查点续跑，并可用 mlwiz-ps/mlwiz-stop 管理进程

## 适用场景

- 批量运行模型选择与风险评估实验并保持可复现
- 从实验结果直接生成论文用的图表与 LaTeX 表格
- 在集群或 GPU 上并行做超参数搜索
- 与同行共享实验结果文件供其离线浏览

## 场景标签

`模型评测` `MLOps` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L15: MLWiz runs end-to-end research experiments from two YAML files:
> L19: - ⚡ runs model selection and risk assessment in parallel with Ray (CPU, GPU or cluster)

## 星数曲线

```mermaid
xychart-beta
    title "diningphil/mlwiz 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5c60376d459b` · [字段定义](../../DATASET.md)*
