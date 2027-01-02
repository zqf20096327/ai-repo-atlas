# rotexpro/Football-Manager-Project

⭐ 12 · GDScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rotexpro/Football-Manager-Project) · 个人维护

**受 PES 2017 启发的足球经理游戏项目，演示游戏 AI 技术**

一个受 PES 2017 与 Top Eleven 启发的足球经理游戏项目，当前阶段实现了行为树与状态机等 AI 技术来控制球员在球场上的移动，并包含数据结构、算法与 SQL 基础。README 描述了“球队大脑/球员大脑”三层架构：球员的类神经网络将比赛上下文、体能、压力等输入向量经隐藏层激活函数计算，输出经 softmax 归一化的动作概率（射门/传球/盘带等），并按事件反馈调整权重。项目附带 Medium 文章与 YouTube 视频说明实现过程，README 未提供安装与运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为树控制球员在球场上的移动
- 球员大脑模型：8–12 维输入向量经 sigmoid/tanh 激活输出 softmax 归一化的动作概率
- 动作选择支持确定性取最大值或按概率采样两种方式
- 使用 SQLite 存储数据

## 适用场景

- 学习足球经理游戏中的行为树与状态机设计
- 了解游戏 AI 中类神经网络决策向量的建模方式
- 查看配套文章与视频了解项目实现思路

## 场景标签

 · 领域:游戏/游戏AI

## 证据(README 行号)

> L5: This project is a football manager game inspired by PES 2017 and Top Eleven. It is meant to feature the tactics used
> L12: The behaviour tree is a custom AI behaviour designed to control the movement of players around the pitch
> L33: Each player has a Player Brain, and each team has a Team Brain.

## 星数曲线

```mermaid
xychart-beta
    title "rotexpro/Football-Manager-Project 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ef20cf0ed104` · [字段定义](../../DATASET.md)*
