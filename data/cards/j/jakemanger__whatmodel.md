# jakemanger/whatmodel

⭐ 66 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按本机内存/预算筛选可运行 AI 模型的开放排行榜**

whatmodel.sh 是一个聚合已发布基准测试结果（46,452 条，覆盖 576 个基准）的 AI 模型排行榜，覆盖文本、图像、视频、TTS、STT 等类别，共收录 980 个模型，每个模型给出综合分数、API 价格、运行所需内存与获取方式。用户可通过 curl 命令按本机 RAM/VRAM 过滤（支持 macOS/Linux/Windows），网页版提供分数尺度选择与价格/内存图表。数据定期更新，本地运行条目标注 llama.cpp、LM Studio 等获取途径。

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

- 聚合 46,452 条公开基准结果，合成单一分数排名 980 个模型
- curl 命令按本机 RAM/VRAM 过滤可运行的模型（Mac/Linux/Windows）
- 每个模型标注价格、所需内存、上下文长度与获取链接
- 覆盖 llm/图像/视频/TTS/STT 等多模态类别

## 适用场景

- 查我的 16GB Mac/12GB 显卡能跑哪些模型
- 按预算比较各模型的分数与 API 价格
- 找某个模型本地运行需要的内存和下载途径

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: whatmodel.sh: find the best AI models you can run
> L3:  The open AI model leaderboard. Every model is ranked by one score built from 46,452 published benchmark results, wi
> L15: Run `curl "whatmodel.sh/?mac=$(sysctl -n hw.memsize)"` to see what your Mac can run, or `curl whatmodel.sh` for thi

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 51 --> 67
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 66, 66]
```

2026-11-21 52 → 2026-12-20 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6f2609aaaef3` · [字段定义](../../DATASET.md)*
