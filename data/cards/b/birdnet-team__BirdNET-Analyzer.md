# birdnet-team/BirdNET-Analyzer

⭐ 1,787 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/birdnet-team/BirdNET-Analyzer) · [官网](https://birdnet-team.github.io/BirdNET-Analyzer/) · 组织维护

**科研人员在本地录音中检测鸟类等动物声音的分析工具**

在本地计算机上运行 BirdNET 模型，对 wav/flac/mp3 等格式的录音进行物种检测，输出 Raven 选择表、Audacity 标签、CSV/Parquet 等结果。提供 Windows/macOS/Linux 桌面应用与命令行工具，支持按地点和周数限制候选物种、人工审核检测片段、用自有标注数据训练自定义分类器、模型评估与相似声音搜索。分析全程本地运行，录音与结果不出本机。由康奈尔鸟类学实验室保护生物声学中心开发。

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

- BirdNET 3.0 模型覆盖 11,725 类，含 9,788 种鸟类及约 1,900 种其他动物
- 可基于自有标注录音训练 BirdNET 未知物种/声音的自定义分类器
- 按地点与周数限制物种列表，支持逐物种设置置信阈值
- 提供 GUI、命令行（analyze/segments/species/train/evaluate 等）与 Python API

## 适用场景

- 批量分析野外录音采集到的鸟类声学监测数据
- 将模型检测与我的人工标注对比，评估模型在我数据上的表现
- 为研究目标物种训练自定义声学分类器
- 在大型录音集合中搜索与示例声音相似的片段

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L20: BirdNET-Analyzer finds birds and other animals in sound recordings.
> L21: It runs the BirdNET models on your own computer, as an application for Windows, macOS and Linux or from the command
> L168: Developed by the K. Lisa Yang Center for Conservation Bioacoustics at the Cornell Lab of Ornithology in collaborat

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdNET-Analyzer 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1755 --> 1788
    line [1757, 1759, 1760, 1762, 1764, 1766, 1767, 1771, 1773, 1775, 1778, 1779, 1780, 1781, 1784, 1785, 1784, 1785, 1786]
```

2026-11-25 1,757 → 2026-12-24 1,786（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8a1433823f8a` · [字段定义](../../DATASET.md)*
