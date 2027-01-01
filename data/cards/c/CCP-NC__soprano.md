# CCP-NC/soprano

⭐ 13 · Python · LGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/CCP-NC/soprano) · [官网](https://ccp-nc.github.io/soprano/) · 组织维护

**供晶体学科研人员批量生成、处理和分析晶体结构数据的 Python 库**

由 CCP for NMR Crystallography 开发维护的 Python 库，面向晶体学与模拟研究人员，用于生成、操作、运行计算和分析大规模晶体结构数据集，尤其针对 AIRSS 随机结构搜索输出。核心机制包括：AtomsCollection 批量管理结构集合、周期性边界下最近原子距离算法、将 .magres NMR 参数转换为物理量并做粉末谱近似或对接 SIMPSON 仿真、基于 SciPy 层次聚类与 k-means 的结构分类，以及向 HPC 队列系统提交计算的 Submitter 类。对称性分析依赖可选的 moyo/spglib 后端，需 pip 自行选择安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AtomsCollection 与 AtomProperty 批量处理结构数据集
- 读取 .magres 并计算各向同性、四极与偶极耦合等 NMR 物理量
- 对称性分析支持 moyo（Rust 实现）与 spglib 两种可选后端
- 内置 AI Agent Skills（soprano-nmr / spin-systems / structures），可用 npx skills 安装

## 适用场景

- 分析 AIRSS 搜索产生的大量候选晶体结构并寻找多形体
- 从 CASTEP 等输出的 .magres 文件提取化学位移与耦合参数并模拟粉末谱
- 批量生成结构并向 HPC 集群自动提交计算任务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Soprano is a Python library developed and maintained by the CCP for NMR Crystallography as a tool to help scientists
> L117: ## AI Agent Skills
> L146: ### Machine learning and phylogenetic analysis

## 星数曲线

```mermaid
xychart-beta
    title "CCP-NC/soprano 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13e94204e71a` · [字段定义](../../DATASET.md)*
