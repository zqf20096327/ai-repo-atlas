# ROBERT-ADDO-ASANTE-DARKO/basketball_analysis

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/ROBERT-ADDO-ASANTE-DARKO/basketball_analysis) · 个人维护

**从篮球转播视频生成球员统计与事件分析的视觉管线**

以单路转播视频为输入的计算机视觉管线：检测并追踪球员、裁判与球，经单应性映射到球场坐标，通过球衣号码（YOLO 微调检测 + PARSeq 零样本读取）关联名单识别球员身份；随后判定持球者，输出传球、抢断、投篮、篮板、助攻、无球跑位与掩护等事件，并计算速度、距离、防守压力与球队间距等指标，产出带叠加层的视频、CSV 统计与热图。CPU 约 2.7 秒/帧，支持 GPU 加速与 Modal 云端推理；输入视频需自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单相机无额外硬件，逐帧单应性映射给出米制球场坐标
- 球衣号码检测（IDF1 0.485→0.827）拼接断裂轨迹并匹配名单
- 动作检测覆盖传球/投篮/抢断及多种无球跑位与掩护，投篮通过记分牌与姿态交叉确认
- 裁判位置、速度与三分手势从姿态读取并用于裁定 2/3 分

## 适用场景

- 从一场比赛的转播录像批量提取球员与球队统计数据
- 逐帧核查传球、投篮、掩护等事件生成比赛报告
- 分析裁判站位与对每次判罚的覆盖情况

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Player and team statistics from a single broadcast video of a basketball game.** The pipeline tracks the players, 
> L59: 1. **Detection and tracking.** A YOLO model detects players, referees, the ball and the hoop, and ByteTrack follows
> L64: 6. **Events.** Passes and turnovers come from the order of ball holders. Shots, makes and rebounds come from the ba

## 星数曲线

```mermaid
xychart-beta
    title "ROBERT-ADDO-ASANTE-DARKO/basketball_analysis 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2ae784cf86bc` · [字段定义](../../DATASET.md)*
