# debbynirwan/tfd_cpp

⭐ 16 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/debbynirwan/tfd_cpp) · 个人维护

**给开发者提供 TFD/HTN 任务规划算法的 C++ 库**

实现 Total-order Forward Decomposition 算法的 HTN 规划器 C++17 库，算法依据《Automated Planning: Theory & Practice》一书中的 Total-order STN Planning，是 Pyhop 的 C++ 版本（后继为 GTPyhop）。开发者需自行编写 Planning Domain（方法与算子）与 Planning Problem（初始状态与任务），库通过 FindPlan()/TryToPlan() 输出行动序列；默认搜索深度上限 20000 层，可传入更高限制，并提供日志函数观察规划过程。构建依赖支持 C++17 的编译器、CMake ≥3.14 与 GTest（单元测试用），经 cmake/make 安装后可在项目中以 find_package 或 add_subdirectory 方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 TFD（Total-order Forward Decomposition）HTN 规划算法
- 搜索深度默认上限 20000 层，可自定义以支持更长计划
- 提供日志回调接口观察规划过程
- 附带 simple_travel 示例说明 Domain/Problem 编写方式

## 适用场景

- 为需要任务分解规划的应用编写 Domain 与 Problem 并求解行动序列
- 将 HTN 规划能力以 C++ 库形式集成进机器人或游戏等 C++ 项目
- 参考示例学习 TFD 算法与 Pyhop 风格的规划建模

## 场景标签

 · 领域:人工智能/自动规划

## 证据(README 行号)

> L4: Total-order Forward Decomposition Algorithm: an HTN Planner library.
> L6: This library provides the TFD algorithm - an HTN Planner so that developers can focus on writing Planning Domain and
> L11: This library is a C++17 version of Pyhop, whose successor is GTPyhop.

## 星数曲线

```mermaid
xychart-beta
    title "debbynirwan/tfd_cpp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-26 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9effec090d75` · [字段定义](../../DATASET.md)*
