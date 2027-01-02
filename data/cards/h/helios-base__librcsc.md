# helios-base/librcsc

⭐ 31 · C++ · LGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/helios-base/librcsc) · 组织维护

**RoboCup 足球仿真 2D 球队开发基础库**

为 RoboCup Soccer Simulation 开发仿真足球队及相关工具的基础库，兼容 rcssserver-18（L6）。提供 C++20 编写的球队开发基础设施与配套工具（如 rcg2txt，L48），通过 TCP 与 rcssserver 连接（L75-76），面向参加 RoboCup 仿真 2D 项目的开发者。以 CMake 构建，默认安装到 ~/.local，可作为 CMake 库被引用（L68-69）；依赖 Boost 头文件，zlib/libdeflate/CppUnit 为可选（L15-18）。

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

- 兼容 rcssserver-18 的球队开发基础库
- 配套工具如 rcg2txt 可解析比赛日志
- CMake 集成：find_package 后链接 librcsc::rcsc
- 可选 zlib/libdeflate 支持压缩游戏日志读写

## 适用场景

- 为 RoboCup 2D 仿真赛开发自己的球队 Agent
- 解析和查看比赛日志文件
- 开发与 rcssserver 配合的分析工具

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: librcsc is a basic library to develop a simulated soccer team and related tools for the RoboCup Soccer Simulation.
> L13: - A C++20 compiler (GCC or Clang). The programs using librcsc also have to be compiled with C++20.
> L68: find_package(librcsc CONFIG REQUIRED)

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/librcsc 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-04 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `148c100defe2` · [字段定义](../../DATASET.md)*
