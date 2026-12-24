# jakemanger/whatmodel

⭐ 69 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按分数排名 AI 模型的公开排行榜，按内存与价格筛选可运行模型**

whatmodel.sh 维护的开放模型排行榜：基于 48,071 条已发布基准结果综合为单一分数，对 988 个模型排名，附 API 价格、运行所需内存与运行入口。覆盖文本、图像、视频、TTS、STT 等类别，支持按 Mac 内存（16GB–128GB）、显卡（12GB/24GB）等配置筛选，并可按 LMArena、ARC、GPQA 等评测集切换分数口径。通过 curl 命令在终端获取与本机匹配的列表，网站提供交互版本；部分模型标注 not yet calibrated。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48,071 条基准结果综合为单一分数，覆盖 988 个模型
- 按本机 RAM/VRAM（Mac、Linux、Windows）筛选可运行模型
- 提供 score vs 价格、score vs 内存图表与逐档榜单
- curl 命令直接在终端获取列表或本机匹配结果

## 适用场景

- 为我的 16GB Mac 找当前能跑的模型
- 按 API 价格与分数对比选模型
- 查看图像/视频/TTS 等类别的模型排名

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: whatmodel.sh: find the best AI models you can run
> L3:  The open AI model leaderboard. Every model is ranked by one score built from 48,071 published benchmark results, wi
> L7: updated 2026-12-21 22:16 UTC · 988 models · scores combine 577 benchmarks · how it works · benchmark your machine · 

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 51 --> 70
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 66, 67, 69]
```

2026-11-25 52 → 2026-12-24 69（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dbfa48d9aa70` · [字段定义](../../DATASET.md)*
