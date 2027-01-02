# helios-base/helios-base

⭐ 52 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/helios-base/helios-base) · 组织维护

**RoboCup 2D 足球仿真 teams 的示例队伍实现**

面向 RoboCup Soccer 2D Simulator 的示例球队代码，可配合 rcssserver-16 运行。通过 cmake-helper.sh 或 Autotools 从源码构建，构建产物为可执行文件与 start.sh 启动脚本；依赖 librcsc 库并支持自定义其安装路径，提供测试命令与跨机器/锦标赛部署的打包说明。README 附相关论文列表（含 HELIOS2012/2018 冠军队伍文献），供研究者作为基线实现使用。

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

- 与 rcssserver-16 配合运行的完整示例球队
- cmake-helper.sh 一键构建/测试/打包
- 支持 CMake 与 Autotools 两套构建方式
- librcsc 安装路径可通过 CMAKE_ARGS 自定义

## 适用场景

- 作为 RoboCup 2D 仿真球队的起步代码
- 在锦标赛或另一台计算机上部署运行球队
- 复现或引用 HELIOS 系列队伍的研究工作

## 场景标签

 · 领域:机器人仿真/多智能体研究

## 证据(README 行号)

> L4: helios-base is a sample team for the RoboCup Soccer 2D Simulator.
> L5: All programs can work with rcssserver-16.
> L15:  - librcsc 20270101.03 or later (the `develop` branch) https://github.com/helios-base/librcsc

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e3fc84beb320` · [字段定义](../../DATASET.md)*
