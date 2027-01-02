# KalanosAI/kalanos

⭐ 51 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/KalanosAI/kalanos) · [官网](https://kalanos.ai/grader) · 组织维护

**机器人数据集质量审计 CLI：训练前检查数据缺陷**

本地运行的机器人数据质量评分 CLI，读取 LeRobot v2/v3、HDF5、MCAP/ROS 2、CSV 与 JSON 数据集，检查关节信号平线、丢样、时钟抖动、指令-记录偏差及视频冻结帧/模糊/曝光问题，输出 0–100 分与 episode 级 Pass/Review/Blocked/Unknown 判定，生成 HTML 与 JSON 报告。本地审计无需账号或 API key，数据不上传；发布到 hub.kalanos.ai 为可选。提供 GitHub Action 在训练前门控 CI，并可通过插件在编辑器中以 skill/MCP 方式调用。部分格式需安装 extras。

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

- 支持 LeRobot v2/v3、HDF5、MCAP/ROS 2、CSV、JSON 数据集读取
- 检查平线通道、丢样、时钟抖动、噪声指令与相机冻结帧
- 输出 HTML/JSON 报告，支持 --fail-on 在 CI 中门控
- 编辑器插件通过 skill 与只读 MCP 连接调用审计能力

## 适用场景

- 模仿学习训练前排查数据集中的冻结相机与平线关节
- 在 CI 流水线中按判定结果阻止坏数据进入训练
- 在数据集卡片上发布公开审计报告与徽章
- 在编辑器里用自然语言查询哪些 episode 需要复核

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: **Catch bad robot recordings before you burn GPU hours.** Kalanos is a local, open-source robotics data quality grad
> L64: - Writes an HTML report to inspect and JSON to automate. Gate CI with `--fail-on`.
> L94: Add this step after checkout and after your recordings are available on the runner:

## 星数曲线

```mermaid
xychart-beta
    title "KalanosAI/kalanos 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 53
    line [11, 12, 13, 47, 50, 50]
```

2026-12-23 11 → 2027-01-02 50（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ab25ac43ee3b` · [字段定义](../../DATASET.md)*
