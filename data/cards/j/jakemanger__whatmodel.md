# jakemanger/whatmodel

⭐ 69 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按硬件与预算筛选可运行 AI 模型的公开排行榜**

一个开放 AI 模型排行榜：基于 48,123 条已发布基准结果合成单一分数，对 991 个模型排序，标注 API 价格、所需内存与运行方式，覆盖文本、图像、视频、TTS、STT 等类别。通过 curl 命令按本机 RAM/显存在终端查询，网站支持按电脑或预算过滤，另有分数与价格、内存的对照图表及多套基准集合筛选。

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

- 单一分数基于 48,123 条基准结果，覆盖 991 个模型
- curl 按本机 RAM/显存查询可运行的模型（macOS/Linux/Windows）
- 同时标注 API 价格、本地内存需求与运行入口（llama.cpp/LM Studio 等）
- 支持多套基准集合筛选与 not yet calibrated 标记

## 适用场景

- 查询我这台 Mac / 这块显卡能跑哪些模型
- 按预算比较 API 模型的价格与分数
- 查看文本、图像、视频、语音生成模型的最新排名

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 48,123 published benchmark results, wi
> L7: updated 2026-12-22 23:05 UTC · 991 models · scores combine 578 benchmarks · how it works · benchmark your machine · 

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 51 --> 70
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 66, 67, 69, 69]
```

2026-11-26 52 → 2026-12-25 69（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `833ecb761d0b` · [字段定义](../../DATASET.md)*
