# helios-base/helios-base

⭐ 52 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/helios-base/helios-base) · 组织维护

**RoboCup 2D 足球仿真比赛的示例球队代码**

helios-base 是 RoboCup 足球仿真 2D 联赛的示例球队实现，配合 rcssserver-16 运行。README 给出基于 CMake 的构建脚本 cmake-helper.sh，也支持 Autotools 编译；依赖 C++20 编译器与 librcsc 库，构建产物位于 build/bin 并附启动脚本 start.sh。面向参加或研究 RoboCup 仿真的开发者与科研人员，附多篇相关论文引用及打包到其他机器参赛的说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 cmake-helper.sh 一键构建/测试脚本，支持 CMake 与 Autotools 两种编译方式
- 依赖 librcsc 库，可通过 CMAKE_ARGS 指定自定义安装路径
- 提供打包功能以便在其他计算机或锦标赛环境运行球队
- 附 HELIOS Base 相关论文与系列研究成果引用

## 适用场景

- 作为起点开发自己的 RoboCup 2D 仿真球队
- 搭建本地仿真比赛环境进行多智能体实验
- 在锦标赛机器上打包部署球队程序

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4: helios-base is a sample team for the RoboCup Soccer 2D Simulator.
> L5: All programs can work with rcssserver-16.

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/helios-base 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-12-04 51 → 2027-01-02 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b37befd65434` · [字段定义](../../DATASET.md)*
