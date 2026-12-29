# jakemanger/whatmodel

⭐ 70 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**帮用户按硬件与预算筛选可运行 AI 模型的排行榜**

whatmodel.sh 是一个 AI 模型排行榜站点：汇总 48,190 条已发表基准结果，为 998 个模型计算单一分数，并附 API 价格、运行所需内存与获取入口。覆盖文本、图像、视频、语音合成、语音识别等类别。用户可通过 curl 命令传入本机内存/显存参数（macOS/Linux/Windows 提供对应命令），在终端或网站上按硬件与预算筛选模型，站点还提供分数-价格、分数-内存图表及可选基准集合切换。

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

- 998 个模型按 578 个基准合并的单分数排名
- curl 命令传入本机 RAM/VRAM 即可筛选可运行模型
- 覆盖 llm/image/video/tts/stt/decision 六类模型
- 提供分数-价格与分数-内存图表及多基准集合过滤

## 适用场景

- 查我的 16GB Mac 能跑哪些模型
- 按 API 价格与分数比较选模型
- 找某模型本地运行所需内存与下载入口

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 48,190 published benchmark results, wi
> L7: updated 2026-12-24 22:13 UTC · 998 models · scores combine 578 benchmarks · how it works · benchmark your machine · 
> L13: Filtering keeps overall scores. On the site, choose **within selected set** to use only that set’s evaluations. Mod

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-29"]
    y-axis "stars" 52 --> 71
    line [53, 54, 55, 56, 59, 63, 64, 65, 66, 67, 69, 70, 70]
```

2026-11-30 53 → 2026-12-29 70（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d27155922b12` · [字段定义](../../DATASET.md)*
