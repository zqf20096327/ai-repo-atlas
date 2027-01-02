# facebookresearch/BenchMARL

⭐ 703 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/facebookresearch/BenchMARL) · [官网](https://benchmarl.readthedocs.io) · 组织维护

**MARL 多智能体强化学习基准测试与训练库**

基于 TorchRL 后端的多智能体强化学习训练与基准测试库，通过统一接口接入 9 种算法（MAPPO、QMIX、MASAC 等）、6 种环境（VMAS、SMACv2、MPE 等）与 6 类模型（MLP、GRU、GNN 等），以 hydra 管理配置并绑定版本默认配置保证可复现，报告兼容 marl-eval。面向研究者比较新方法与现有方案，也可作为训练库直接运行实验。环境依赖均为可选，评估视频渲染需要系统安装 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种 MARL 算法与 6 种环境的标准化接口
- hydra 配置版本化绑定，支持 multi-run 与 slurm 并行
- 报告与绘图兼容 marl-eval 统计格式
- 通过抽象基类扩展自定义算法/任务/模型

## 适用场景

- 将新提出的 MARL 算法与现有算法做可复现对比
- 在 VMAS/SMACv2 等环境中快速跑通多智能体训练实验
- 生成统计强度达标的基准评估图表

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: BenchMARL is a Multi-Agent Reinforcement Learning (MARL) training library created to enable reproducibility
> L26: Its mission is to present a standardized interface that allows easy integration of new algorithms and environments 
> L166: BenchMARL is a full-pipline unified training library with the goal of enabling users to run

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/BenchMARL 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 691 --> 703
    line [692, 693, 694, 696, 697, 698, 699, 700, 701, 702, 702]
```

2026-12-03 692 → 2027-01-02 702（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `39598a78fb7b` · [字段定义](../../DATASET.md)*
