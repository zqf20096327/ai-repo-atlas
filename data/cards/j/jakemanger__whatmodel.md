# jakemanger/whatmodel

⭐ 69 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**AI 模型排行榜：按硬件/预算筛选可运行的模型**

一个公开的 AI 模型排行榜：将 578 个基准的 48,129 条已发布评测结果合成单一分数，对 991 个模型排序，同时列出 API 价格、本地运行所需内存与运行方式，覆盖 llm、图像、视频、tts、stt 等类别。用户可通过 curl 命令按本机 RAM/VRAM 或预算过滤（支持 macOS/Linux/Windows），也有网页交互版本；支持按评测子集（如 LMArena）切换计分口径，未共享分数尺度的模型标注为未校准。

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

- 578 个基准、48,129 条评测合成单一排名分数
- curl 命令按本机内存/GPU 显存过滤可运行模型
- 每个模型附带 API 价格、所需内存与运行命令
- 覆盖 llm/图像/视频/tts/stt 多类模型

## 适用场景

- 查看我的 Mac 或显卡内存能跑哪些本地模型
- 按每百万 token 价格挑选性价比模型
- 在终端里快速查询当前模型排名

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 48,129 published benchmark results, wi
> L7: updated 2026-12-23 22:08 UTC · 991 models · scores combine 578 benchmarks · how it works · benchmark your machine · 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `40d820881816` · [字段定义](../../DATASET.md)*
