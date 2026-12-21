# birdnet-team/BirdNET-Analyzer

⭐ 1,784 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/birdnet-team/BirdNET-Analyzer) · [官网](https://birdnet-team.github.io/BirdNET-Analyzer/) · 组织维护

**为科研音频数据处理的鸟类与动物声音识别分析器**

在本地计算机上运行 BirdNET 模型的声学数据分析工具，识别录音中的鸟类及其他动物。提供 Windows/macOS/Linux 桌面应用与命令行，也以 Python 包和 Docker 镜像发布。功能覆盖录音或整文件夹分析（wav/flac/mp3/ogg/aiff）、按地点与周数限定物种、检出片段复核、基于自有标注训练自定义分类器、模型评估与相似声音搜索。分析全程在本地运行，录音与结果不上传。默认包含 BirdNET 3.0 模型（11,725 类）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别范围覆盖 9,788 种鸟与约 1,900 种其他动物
- 支持自定义分类器训练、模型评估与相似声音搜索
- 输出 Raven/Audacity/Kaleidoscope/CSV/Parquet 格式
- 提供 GUI、CLI、Python API 与 Docker 多种使用方式

## 适用场景

- 批量分析野外录音采集站的大规模音频数据
- 按地点与季节限定预期物种提高检出针对性
- 用自建标注数据训练专属物种或声音的分类器
- 评审检出片段并标注置信阈值

## 场景标签

`科研工具` `数据分析` `微调` · 领域:效率与自动化

## 证据(README 行号)

> L20: BirdNET-Analyzer finds birds and other animals in sound recordings.
> L21: It runs the BirdNET models on your own computer, as an application for Windows, macOS and Linux or from the command
> L43: |BirdNET 3.0|11,725|The default. 9,788 bird species, about 1,900 other animals (insects, amphibians, mammals, fish 

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdNET-Analyzer 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1754 --> 1787
    line [1756, 1757, 1759, 1760, 1762, 1764, 1766, 1767, 1771, 1773, 1775, 1778, 1779, 1780, 1781, 1784, 1785, 1784]
```

2026-11-22 1,756 → 2026-12-21 1,784（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ac96a8725b5c` · [字段定义](../../DATASET.md)*
