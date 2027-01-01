# helios-base/helios-base

⭐ 52 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/helios-base/helios-base) · 组织维护

**RoboCup 2D 足球仿真参赛球队的示例实现**

HELIOS Base 是 RoboCup Soccer 2D Simulator 的示例球队代码包，可配合 rcssserver-16 运行。需 C++20 编译器、CMake 3.16+ 与 librcsc 库，通过仓库自带的 cmake-helper.sh 脚本构建，也支持 Autotools 编译路径；构建产物含可执行文件与启动脚本，连上 rcssserver 即可让球队上场。提供测试命令与跨机比赛用的打包方式，并附论文与相关工作引用列表。面向 RoboCup 仿真 2D 组的参赛者与研究者作为起点代码。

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

- 提供可编译运行的 RoboCup 2D 仿真球队完整示例
- cmake-helper.sh 一键构建/测试，另支持 Autotools
- 依赖 librcsc，支持指定自定义安装路径
- build/bin 内阵型与配置文件以符号链接指向 src，编辑后无需重编译

## 适用场景

- 作为 RoboCup 仿真 2D 组新球队的起步代码
- 在 rcssserver 环境中运行多智能体足球对抗实验
- 复现 HELIOS 系列论文中的仿真球队行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4: helios-base is a sample team for the RoboCup Soccer 2D Simulator.
> L5: All programs can work with rcssserver-16.
> L15:  - librcsc 20261225.01 or later (the `develop` branch) https://github.com/helios-base/librcsc

## 星数曲线

```mermaid
xychart-beta
    title "helios-base/helios-base 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-12-03 51 → 2027-01-01 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dfe9f7ad6dae` · [字段定义](../../DATASET.md)*
