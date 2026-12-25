# datachain-ai/datachain

⭐ 2,834 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/datachain-ai/datachain) · [官网](https://docs.datachain.ai) · 组织维护

**为 S3/GCS/Azure 非结构化数据提供类型化、版本化数据集的 Python 库**

Python 库，用于处理 S3、GCS、Azure 与本地存储中的大规模文件集合：对图像、视频、音频与传感器记录运行读取器和模型，结果保存为类型化、版本化数据集（自有 Parquet/Lance/CSV 或本地 SQLite Dataset DB）。支持增量更新与断点续跑，提供 LeRobot、ROS 2/MCAP、HDF5、RLDS、WebDataset 等 API，并可通过 skill 供 Claude Code、Codex 等编码代理在会话中查询保存的元数据并续写代码。可选 DataChain Studio 提供团队共享与集群作业。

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

- 支持 LeRobot、ROS 2/MCAP、HDF5、RLDS、WebDataset 等机器人与多模态格式的读取 API
- 类型化、版本化数据集，支持零拷贝注册 Parquet/Lance/CSV 湖
- delta 更新只处理变更文件并复用已保存结果；含并行、下载重叠与 checkpoint
- 提供 skill 安装命令，供编码代理（claude/codex/cursor 等目标）查询与续写

## 适用场景

- 从机器人演示录制中筛选与导出训练数据选择
- 调查模型失败案例、寻找数据覆盖缺口
- 读取存储元数据先盘点百万级对象再决定读取内容
- 跨会话保存元数据并由编码代理继续分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: DataChain is a Python library for processing large file collections in S3, GCS, Azure and local storage.
> L8: Run your readers and models over images, video, audio and sensor recordings, then save the results as typed, version
> L14: - **Training and evaluation:** combine metadata and model outputs, select useful examples, and export datasets to t

## 星数曲线

```mermaid
xychart-beta
    title "datachain-ai/datachain 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2831 --> 2836
    line [2832, 2833, 2832, 2833, 2835, 2834, 2835, 2834, 2834]
```

2026-11-26 2,832 → 2026-12-25 2,834（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `11b2d484ed7d` · [字段定义](../../DATASET.md)*
