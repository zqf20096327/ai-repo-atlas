# vikramnagashoka/rosbag-resurrector

⭐ 26 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vikramnagashoka/rosbag-resurrector) · 个人维护

**面向机器人开发者的 ROS 2 rosbag 数据分析工具**

针对 ROS 2 MCAP bag 文件的 pandas 式数据分析工具，功能包括自动质量校验（评分与丢包/间隙检测）、多话题时间同步、面向 ML 训练集的导出（Parquet/CSV/HDF5/LeRobot/RLDS 等）、CLIP 语义搜索与 PlotJuggler 兼容的 WebSocket 桥接。面向需要回放与排查录制数据的机器人团队。无需安装 ROS，提供 pip 包与 .deb/.dmg 独立二进制，并可作为 MCP 服务器与 skills 接入 Claude Code、Codex、Cursor、VS Code Copilot 等编码代理，工具输出有大小上限以适配代理上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 ROS 安装，pip install 即可在 Linux/macOS/Windows 运行
- 质量检查输出 0-100 评分及丢包、间隙、乱序等问题清单
- 导出 Parquet、CSV、HDF5、NumPy、Zarr、LeRobot、RLDS 格式
- 提供 MCP 服务器与五个 skills，供编码代理直接读取 bag 数据

## 适用场景

- 分析录制后的 rosbag 数据，替代一次性转 CSV 脚本
- 对 bag 文件夹批量做质量检查并接入 CI 门禁
- 把 bag 话题导出为训练集供 ML 流程使用
- 让编码代理直接查询与解释 bag 文件内容

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L13: A pandas-like data analysis tool for **ROS 2 (MCAP)** bag files — with automatic quality validation, multi-stream s
> L15: **No ROS installation required.** Works on Linux, macOS, and Windows with just `pip install`.
> L96: Resurrector gives a coding agent (Claude Code, Codex, Cursor, VS Code Copilot) tools that read your bags directly: 

## 星数曲线

```mermaid
xychart-beta
    title "vikramnagashoka/rosbag-resurrector 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a405d5add33e` · [字段定义](../../DATASET.md)*
