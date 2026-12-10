# helios-base/librcsc

⭐ 31 · C++ · LGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/helios-base/librcsc) · 个人维护

**RoboCup 2D 仿真足球队开发基础 C++ 库**

为 RoboCup 足球仿真（2D）开发仿真球队及相关工具的基础库，兼容 rcssserver-18。以 C++17 编写，通过 CMake 构建安装到 ~/.local，提供头文件、库文件及 rcg2txt 等工具，支持以 find_package 方式被其他 CMake 项目引用。依赖 Boost（仅头文件）、CMake 3.16+；zlib、libdeflate、CppUnit 为可选项。采用 LGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 rcssserver-18 的球队开发基础库
- CMake 构建流程并提供 cmake-helper.sh 辅助脚本
- 附带 rcg2txt 等工具处理比赛日志
- 可被 CMake 项目以 CONFIG 方式引用

## 适用场景

- 开发参加 RoboCup 2D 仿真组的球队程序
- 编写读取/转换比赛日志（game log）的工具
- 基于该库构建 RoboCup 仿真相关的教学与研究项目

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: librcsc is a basic library to develop a simulated soccer team and related tools for the RoboCup Soccer Simulation.
> L6: All programs can work with rcssserver-18.

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/librcsc 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-11 31 → 2026-12-10 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c2096da476ad` · [字段定义](../../DATASET.md)*
