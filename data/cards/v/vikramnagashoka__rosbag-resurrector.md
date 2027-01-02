# vikramnagashoka/rosbag-resurrector

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vikramnagashoka/rosbag-resurrector) · 个人维护

**给机器人开发者的 ROS 2 数据包分析工具：检查、搜索、导出**

面向 ROS 2 (MCAP) bag 文件的 pandas 风格分析工具，无需安装 ROS。提供质量校验（health_check 输出 0-100 分与丢包/间隙等问题）、多话题时间同步、ML 导出（Parquet/CSV/HDF5/NumPy/Zarr/LeRobot/RLDS）、CLIP 语义搜索（用自然语言描述检索帧）和 PlotJuggler 兼容的 WebSocket 桥。还向编码 Agent（通过 MCP 与技能）暴露 14 个工具，供 Claude Code/Codex 等直接读取 bag。Python 3.10-3.14，pip 或独立二进制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 质量校验：丢包、时间间隙、乱序检测，0-100 健康分
- CLIP 语义搜索：自然语言描述定位帧
- 导出 Parquet/CSV/HDF5/NumPy/Zarr/LeRobot/RLDS
- 向编码 Agent 提供 MCP 服务器与 5 个技能（14 个工具）

## 适用场景

- 批量体检录制的 rosbag，筛出丢包或异常的录制
- 用自然语言在大量 bag 里找特定时刻的相机帧
- 把 bag 数据导出成 ML 训练可用的对齐数据集
- 让编码 Agent 直接查询本机 bag 文件

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L13: A pandas-like data analysis tool for **ROS 2 (MCAP)** bag files — with automatic quality validation, multi-stream s
> L112: Resurrector gives a coding agent (Claude Code, Codex, Cursor, VS Code Copilot) tools that read your bags directly.

## 星数曲线

```mermaid
xychart-beta
    title "vikramnagashoka/rosbag-resurrector 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `bcc66d95fbfc` · [字段定义](../../DATASET.md)*
