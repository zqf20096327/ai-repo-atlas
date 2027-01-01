# KalanosAI/kalanos

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/KalanosAI/kalanos) · [官网](https://kalanos.ai/grader) · 组织维护

**机器人数据集质量 CLI：训练前审计录制数据**

本地运行的机器人数据质量评分 CLI，读取 LeRobot、HDF5、MCAP/ROS 2、CSV 与 JSON 格式数据集，检测关节信号平线、采样丢失、时钟抖动、指令噪声及冻结相机帧等问题，按证据输出 0–100 评分与 pass/blocked/review/unknown 判定，生成 HTML 与 JSON 报告。支持通过 GitHub Action 在 CI 中拦截不合格数据，本地审计无需账号或 API key，数据不上传；发布报告到 hub.kalanos.ai 为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测平线关节、时钟抖动、指令-记录偏差与冻结相机帧
- 0–100 评分与逐 episode 的 pass/blocked/review/unknown 判定
- GitHub Action 在训练前于 CI 中拦截不合格数据集
- 本地运行无需账号或 API key，报告发布为可选

## 适用场景

- 模仿学习训练前筛选需要人工复查的 episode
- 在 CI 流水线中阻断低质量录制数据进入训练
- 检查多相机之间的采集时间同步问题

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: **Catch bad robot recordings before you burn GPU hours.** Kalanos is a local, open-source robotics data quality grad
> L47: - Scores LeRobot, HDF5, MCAP/ROS 2, CSV, and JSON datasets from 0–100 where the evidence supports a score. Decides 

## 星数曲线

```mermaid
xychart-beta
    title "KalanosAI/kalanos 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 53
    line [11, 12, 13, 47, 50]
```

2026-12-23 11 → 2027-01-01 50（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `33a715d051d7` · [字段定义](../../DATASET.md)*
