# mzafram2001/f1-fantasy

⭐ 23 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**自动更新的 F1 Fantasy 历史统计开源数据集**

该仓库在每场大奖赛周末后自动抓取、清洗并结构化官方 F1 Fantasy 数据，按赛季/轮次输出标准化 JSON 文件，内容涵盖车手与车队积分明细（排位/冲刺/正赛）、身价波动、选取率与积分榜。数据通过 GitHub Actions 自动更新，README 提供标准 schema 文档与 pandas 直接从 GitHub 加载的示例。声明仅供教育与研究用途，数据来自公开来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每场大奖赛后自动抓取、清洗并结构化官方 F1 Fantasy 数据
- 标准化 JSON schema：Meta / Drivers / Teams 三部分
- 提供积分明细、身价、选取率与车队统计
- GitHub Actions 自动更新数据

## 适用场景

- 获取 F1 Fantasy 历史数据做数据分析与可视化
- 用历史积分与身价数据做机器学习建模
- 查看各赛季车手/车队 Fantasy 积分榜

## 场景标签

 · 领域:体育/开放数据集

## 证据(README 行号)

> L10: An open-source, automated historical dataset of F1 Fantasy statistics.
> L12: This repository automatically fetches, cleans, and structures official F1 Fantasy data after every Grand Prix weeke

## 星数曲线

```mermaid
xychart-beta
    title "mzafram2001/f1-fantasy 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-21"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 19, 21, 22, 23, 23]
```

2026-11-22 16 → 2026-12-21 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5a03b6ac30b4` · [字段定义](../../DATASET.md)*
