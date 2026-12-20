# helios-base/librcsc

⭐ 31 · C++ · LGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/helios-base/librcsc) · 组织维护

**给 RoboCup 2D 仿真足球队开发者提供的基础 C++ 库**

面向 RoboCup Soccer Simulation 的基础开发库，用于构建仿真足球队及相关工具（如 rcg2txt），兼容 rcssserver-18。提供客户端与服务器通信、比赛日志读写等基础能力，以 C++20 编写，通过 CMake 或 Autotools 从源码构建安装，默认装入 ~/.local；依赖 Boost（仅头文件）、zlib/libdeflate 为可选。LGPL v3 许可，附两篇相关论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 rcssserver-18 配合的仿真足球队基础库
- 附带工具（如 rcg2txt）与 gzipped 比赛日志读写
- CMake 项目可经 find_package 直接链接 librcsc::rcsc

## 适用场景

- 为 RoboCup 2D 仿真比赛开发自己的球队程序
- 解析和转换 RoboCup 仿真比赛日志文件
- 基于 HELIOS Base 源码进行多智能体研究实验

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: librcsc is a basic library to develop a simulated soccer team and related tools for the RoboCup Soccer Simulation.
> L13: - A C++20 compiler (GCC or Clang). The programs using librcsc also have to be compiled with C++20.

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/librcsc 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-21 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `07cd5ef3af66` · [字段定义](../../DATASET.md)*
