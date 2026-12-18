# datachain-ai/datachain

⭐ 2,834 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datachain-ai/datachain) · [官网](https://docs.datachain.ai) · 组织维护

**为开发与科研团队处理非结构化数据并生成版本化数据集的 Python 库**

DataChain 是用于处理 S3、GCS、Azure 及本地存储中大规模文件集合的 Python 库：对图像、视频、音频与传感器记录运行读取器和模型，将结果保存为类型化、版本化的数据集（自有 Parquet/Lance/CSV 或内置 Dataset DB）。提供并行处理、断点续跑、增量更新，支持按元数据查询与构建训练集，并附带可供 Claude Code、Codex 等 coding agent 调用的 skill。本地使用无需账号，可选 Studio 提供团队协作与集群作业。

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

- 在对象存储上对图像、视频、音频与传感器记录运行读取器和模型并保存为类型化版本化数据集
- delta 更新仅处理变更文件并复用已保存结果，含并行 worker、下载重叠与 checkpoint
- 提供可安装到 agents/claude/codex/cursor/copilot 等目标的 skill 供 coding agent 使用
- 数据集以开放 Parquet/Lance/CSV 存储或 SQLite/ClickHouse Dataset DB 存储，可零拷贝注册已有数据湖

## 适用场景

- 为机器人学习按传感器主题筛选 LeRobot 录制数据并抽取视频帧
- 组合元数据与模型输出构建训练集并导出到 PyTorch 等训练工具
- 调查模型失败案例、发现数据覆盖缺口
- 用存储元数据盘点百万级对象而无需先读取内容

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: DataChain is a Python library for processing large file collections in S3, GCS, Azure and local storage.
> L54: DataChain + skill delivered verified results **up to 2.7× faster** than no skill.
> L76: # Targets: agents (.agents/skills), claude, codex, cursor, copilot, pi

## 星数曲线

```mermaid
xychart-beta
    title "datachain-ai/datachain 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2830 --> 2836
    line [2832, 2831, 2832, 2833, 2832, 2833, 2835, 2834, 2834]
```

2026-11-19 2,832 → 2026-12-18 2,834（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a4eabae0642` · [字段定义](../../DATASET.md)*
