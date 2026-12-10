# birdnet-team/BirdNET-Analyzer

⭐ 1,779 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/birdnet-team/BirdNET-Analyzer) · [官网](https://birdnet-team.github.io/BirdNET-Analyzer/) · 组织维护

**为科研人员处理音频数据的鸟类声学深度学习分析器**

BirdNET 的深度学习分析脚本集，用于处理大量音频数据或单个音频文件，识别鸟类声音以支持声学分析与研究。目标是让没有计算机背景的科学家能运行分析，仓库持续更新新模型与改进接口。提供 Windows/macOS 安装包、Linux AppImage 与 .deb、PyPI 包（含 CLI 工具与 GUI、嵌入检索、自定义分类器训练等可选扩展）以及 Docker 镜像。源码 MIT 许可。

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

- 识别鸟类声音的深度学习模型（BirdNET 3.0/2.4，模型托管于 Zenodo）
- 提供 CLI 工具：analyze、segments、species、train、evaluate
- 可选扩展：嵌入提取与相似度搜索、超参自动调优训练、GUI
- 多种分发形式：PyPI、安装包/AppImage/.deb、Docker

## 适用场景

- 批量处理野外观测录音并识别鸟类物种
- 训练自定义鸟类声学分类器
- 提取音频嵌入并做相似度检索

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: This repo contains BirdNET scripts for processing large amounts of audio data or single audio files.
> L22: This is the most advanced version of BirdNET for acoustic analyses and we will keep this repository up-to-date with
> L75: Developed by the K. Lisa Yang Center for Conservation Bioacoustics at the Cornell Lab of Ornithology in collaborati

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdNET-Analyzer 星数(近 18 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1746 --> 1782
    line [1749, 1750, 1751, 1754, 1755, 1756, 1757, 1759, 1760, 1762, 1764, 1766, 1767, 1771, 1773, 1775, 1778, 1779]
```

2026-11-11 1,749 → 2026-12-10 1,779（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a4db60158202` · [字段定义](../../DATASET.md)*
