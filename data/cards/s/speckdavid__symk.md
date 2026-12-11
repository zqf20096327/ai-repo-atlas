# speckdavid/symk

⭐ 49 · C · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/speckdavid/symk) · 组织维护

**面向规划研究者的经典最优与 top-k 符号搜索规划器**

基于符号搜索并扩展 Fast Downward 的经典规划器，用于求解给定 PDDL 规划任务的单个最优计划或代价最低的 k 个不同计划；支持 top-k/top-q 配置、无环（loopless）规划、自定义计划选择器框架，以及用 A# 统计最优或成本受限计划数。原生支持条件效果、带公理的派生谓词等较少被其他规划器支持的 PDDL 特性。可通过 unified-planning 的 pip 包使用，也可在 Linux/macOS 上从源码编译，另提供 Apptainer 容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于符号搜索，支持单个最优计划与 top-k/top-q 多计划枚举
- A# 计划计数：统计最优计划或成本上限内计划数（可选 GMP 支持任意精度）
- 原生支持条件效果与带公理的派生谓词等 PDDL 特性
- 提供 unified-planning pip 集成、源码编译与 Apptainer 镜像三种使用途径

## 适用场景

- 为 PDDL 规划任务求解最优计划
- 枚举规划任务的 k 个最优计划或按质量边界筛选
- 统计某规划任务最优或成本受限的计划数量
- 为需要条件效果/公理支持的任务做符号搜索规划

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: SymK is a state-of-the-art classical *optimal* and *top-k* planner based on symbolic search that extends [Fast
> L7: With SymK, it is possible to find a *single optimal plan* or a *set of k different best plans* with the lowest cost 
> L8: In addition, SymK natively supports a variety of PDDL features that are rarely supported by other planners, such as 

## 星数曲线

```mermaid
xychart-beta
    title "speckdavid/symk 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-12 49 → 2026-12-11 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `4e2b81dc269d` · [字段定义](../../DATASET.md)*
