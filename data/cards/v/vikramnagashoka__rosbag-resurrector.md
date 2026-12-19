# vikramnagashoka/rosbag-resurrector

⭐ 26 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vikramnagashoka/rosbag-resurrector) · 个人维护

**机器人 rosbag 数据分析工具：体检、同步、ML 导出与语义检索**

面向 ROS 2 MCAP bag 文件的 pandas 风格数据分析工具，提供自动质量体检（0-100 分，检测丢帧、时间间隙、乱序时间戳）、多流同步、ML 训练数据集导出（Parquet/HDF5/CSV/NumPy/Zarr）、CLIP 语义帧检索和 PlotJuggler 兼容 WebSocket 桥。无需安装 ROS，Python 3.10+ 即可 pip 安装，同时提供 .deb/.dmg 独立二进制；语义检索需安装可选 vision 附加项（本地 CLIP 约 2GB 模型或 OpenAI API 后端）。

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

- bag 质量体检：丢帧、时间间隙、乱序时间戳、消息尺寸异常检测
- 多流同步与 ML 就绪导出（Parquet/HDF5/CSV/NumPy/Zarr）
- CLIP 语义帧检索（本地后端或 OpenAI API 后端可选）
- Web Dashboard、CLI、Python/Jupyter 三种使用界面

## 适用场景

- 分析录制的 rosbag 数据而不必每次写一次性转换脚本
- 为 ML 训练流水线构建版本化数据集
- 排查 bag 录制质量与传感器断连问题
- 用自然语言描述检索 bag 中的片段

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L13: A pandas-like data analysis tool for **ROS 2 (MCAP)** bag files — with automatic quality validation, multi-stream s
> L131: - **Search** — semantic frame search across all your indexed bags ("robot dropping object" → matching clips with t
> L15: **No ROS installation required.** Works on Linux, macOS, and Windows with just `pip install`.

## 星数曲线

```mermaid
xychart-beta
    title "vikramnagashoka/rosbag-resurrector 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6668d65b804e` · [字段定义](../../DATASET.md)*
