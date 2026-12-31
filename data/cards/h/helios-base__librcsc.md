# helios-base/librcsc

⭐ 31 · C++ · LGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/helios-base/librcsc) · 组织维护

**面向 RoboCup 足球仿真开发仿真球队的基础库**

librcsc 是为 RoboCup 2D 足球仿真开发仿真球队及相关工具的基础库，兼容 rcssserver-18。要求 C++20 编译器、CMake 3.16+、Boost 1.70+（仅头文件），zlib/libdeflate/CppUnit 为可选依赖。通过 cmake-helper.sh 脚本构建安装，默认装入 ~/.local，并提供 rcg2txt 等工具；CMake 项目经 find_package 链接使用。附带 HELIOS Base 相关论文引用。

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

- 支持 rcssserver-18 的仿真球队开发基础库
- cmake-helper.sh 一键构建/安装/卸载/测试
- 提供 rcg2txt 等游戏日志处理工具
- zlib/libdeflate 支持 gzip 游戏日志读写

## 适用场景

- 开发 RoboCup 2D 仿真足球比赛的球队程序
- 构建多智能体系统的仿真实验平台
- 解析与查看比赛日志文件

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: librcsc is a basic library to develop a simulated soccer team and related tools for the RoboCup Soccer Simulation.
> L13: - A C++20 compiler (GCC or Clang). The programs using librcsc also have to be compiled with C++20.

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/librcsc 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-02 31 → 2026-12-31 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1e0d35ea2e30` · [字段定义](../../DATASET.md)*
