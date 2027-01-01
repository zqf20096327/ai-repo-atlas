# datachain-ai/datachain

⭐ 2,834 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/datachain-ai/datachain) · [官网](https://docs.datachain.ai) · 组织维护

**给 AI 团队处理 S3/GCS/Azure 非结构化数据并生成版本化数据集**

DataChain 是一个 Python 库，用于处理 S3、GCS、Azure 与本地存储中的大规模文件集合，将读取器与模型的输出保存为带类型、可版本化的数据集，可落盘为 Parquet/Lance/CSV 或存入内置 Dataset DB（本地基于 DuckDB+SQLite）。支持 LeRobot、ROS 2/MCAP、HDF5、RLDS、WebDataset 等机器人与多模态格式，提供 delta 增量更新、断点续跑与并行处理，并附带可安装到 Claude Code、Codex、Cursor 等 coding agent 的技能包供 agent 驱动数据处理流程。Apache-2.0 许可，本地使用无需账号或服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将文件集合与模型输出保存为带类型、版本化的数据集
- 支持 LeRobot、ROS 2/MCAP、HDF5、RLDS、WebDataset 等格式读取
- delta 增量更新与 checkpoint 续跑，无需重读未变更文件
- 提供可安装到多种 coding agent 的 skill（agents/claude/codex/cursor/copilot/pi）

## 适用场景

- 为机器人学习从传感器录制中筛选和整理训练数据
- 结合元数据与模型输出挑选训练样本并导出到训练工具
- 在 agent 会话中用自然语言驱动数据准备任务并跨会话延续
- 通过存储元数据盘点数百万对象而无需先读取内容

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: DataChain is a Python library for processing large file collections in S3, GCS, Azure and local storage.
> L8: Run your readers and models over images, video, audio and sensor recordings, then save the results as typed, version
> L76: # Targets: agents (.agents/skills), claude, codex, cursor, copilot, pi

## 星数曲线

```mermaid
xychart-beta
    title "datachain-ai/datachain 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2027-01-01"]
    y-axis "stars" 2831 --> 2836
    line [2832, 2833, 2832, 2833, 2835, 2834, 2835, 2834, 2834]
```

2026-12-02 2,832 → 2027-01-01 2,834（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d9cf23fdeb61` · [字段定义](../../DATASET.md)*
