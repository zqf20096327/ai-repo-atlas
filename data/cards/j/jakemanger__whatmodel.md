# jakemanger/whatmodel

⭐ 66 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按硬件与预算筛选可运行 AI 模型的公开排行榜**

whatmodel 是一个 AI 模型排行榜网站与终端查询服务：基于 576 个基准的 46,407 条评测结果，对 975 个模型计算统一分数，覆盖文本、图像、视频、TTS、STT 等类别，并附 API 价格、本地运行所需内存与获取渠道。用户可通过 curl 传入自身 RAM/VRAM 信息，筛选本机可运行的模型；README 内嵌完整榜单文本及分数-价格、分数-内存图表。榜单标注未校准模型与 comparison-only 条目。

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

- 基于 46,407 条基准结果的统一分数排行，覆盖 975 个模型
- curl 传入本机 RAM/VRAM 筛选可运行模型（macOS/Linux/Windows 命令给出）
- 榜单附带 API 价格、本地运行内存与推理速度
- 提供分数 vs 价格、分数 vs 内存的对数图表

## 适用场景

- 查看我的 16GB Mac 能本地跑哪些模型
- 按预算对比各模型的 API 价格与分数
- 为 agent 项目挑选本地可运行的开源权重模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 46,407 published benchmark results, wi
> L7: updated 2026-12-17 22:17 UTC · 975 models · scores combine 576 benchmarks · how it works · benchmark your machine · 

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 51 --> 67
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 66]
```

2026-11-20 52 → 2026-12-19 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a2b62568bfd` · [字段定义](../../DATASET.md)*
