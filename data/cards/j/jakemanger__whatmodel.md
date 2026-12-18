# jakemanger/whatmodel

⭐ 65 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按统一评分整合基准成绩的 AI 模型排行榜，按硬件/预算筛选**

whatmodel.sh 发布的开源模型排行榜仓库：将 46,339 条已发表基准结果合并为每模型一个评分，覆盖 973 个模型，附 API 价格、运行所需内存与获取渠道。文本之外包含图像、视频、TTS、STT、决策类榜单。用户可通过 curl 命令按本机 RAM/VRAM 过滤可用模型，或按预设内存档位（16GB–128GB Mac、12/24GB 显卡）查看；站点提供评分集切换与图表。README 中列出大量模型与第三方推理平台链接。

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

- 973 个模型、合并 576 项基准的统一评分排行
- curl 按本机内存/显存过滤可运行模型，支持 Linux/Windows/macOS
- 覆盖 llm、image、video、tts、stt、decision 六类榜单
- 提供 score vs 价格、score vs 内存图表

## 适用场景

- 挑一台 16GB Mac 能本地跑的模型
- 按预算对比 API 模型的价格与评分
- 查某模型需要多少内存、去哪里获取

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 46,339 published benchmark results, wi
> L5: **llm** · image · video · tts · stt · decision
> L7: updated 2026-12-16 22:20 UTC · 973 models · scores combine 576 benchmarks · how it works · benchmark your machine · 

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 51 --> 66
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 65]
```

2026-11-19 52 → 2026-12-18 65（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `05c0412a55da` · [字段定义](../../DATASET.md)*
