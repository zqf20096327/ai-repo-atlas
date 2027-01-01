# ivan-chongmx/SoccerMap

⭐ 58 · Python · 推送 2026-12-15 · [GitHub](https://github.com/ivan-chongmx/SoccerMap) · [官网](https://ivan-chongmx.github.io/SoccerMap/) · 个人维护

**足球比赛视频同步的实时分析工具：控球、控区与预期威胁**

基于开源 SoccerTrack v2 数据集十场比赛构建的足球分析流水线：从 Hugging Face 下载原始数据，经平滑、逐帧统计（每秒 25 次）、特征提取后，用 LightGBM 训练的模型估计每次触球 10 秒内形成射门概率（xT），并生成控球、控区、球队阵型、动量与球员卡片，导出为与比赛录像逐帧同步的网页播放器。面向足球数据分析场景；无计算机视觉，球员位置来自数据集标注；复现完整流程需 Python 3.14、ffmpeg 与约 65 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LightGBM 射门概率模型（测试集 AUC 0.885，留出两场未见比赛）
- 逐帧输出控球、控区、球队阵型与动量，与比赛录像同步
- 点击球员查看实时累计统计、热图与传球图
- 十阶段流水线含核对脚本与 pytest 测试

## 适用场景

- 将比赛数据指标叠加到真实比赛录像上回看分析
- 复现或研究预期威胁（xT）模型的训练与校准
- 生成球队传球网络与平均阵型图

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Behind it is a Python pipeline over ten matches from the open SoccerTrack v2 dataset, and a model that predicts whet
> L21: - **Expected threat (xT).** A trained model estimates the chance of a shot within 10 seconds of each ball action. A

## 星数曲线

```mermaid
xychart-beta
    title "ivan-chongmx/SoccerMap 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 61
    line [21, 51, 52, 54, 55, 56, 57, 58, 58]
```

2026-12-17 21 → 2027-01-01 58（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0ea3bb42da49` · [字段定义](../../DATASET.md)*
