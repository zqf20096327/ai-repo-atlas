# jakemanger/whatmodel

⭐ 53 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**按基准得分、价格和内存给可运行 AI 模型排名的公开榜单**

whatmodel.sh 是一个公开的 AI 模型排行榜：对约 910 个模型按 37,800 条已发表基准结果合成单一分数，同时列出 API 价格、本地运行所需内存与运行入口，覆盖文本、图像、视频、语音合成与语音识别等类别。用户可通过 curl 命令传入本机内存/显存参数，筛选出自己设备能运行的模型，或在网页上按预算过滤。榜单另提供分数-价格、分数-内存图表，并标注未校准与仅对比条目。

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

- 单一分数由 37,800 条已发表基准结果合成
- 按本机内存/显存筛选可运行模型的 curl 接口
- 同时展示 API 价格、本地内存需求与获取链接
- 覆盖 llm/图像/视频/tts/stt/decision 多类模型

## 适用场景

- 想知道自己的 Mac 或显存大小能跑哪些模型
- 在 API 价格与分数之间做预算取舍
- 查找某模型本地运行所需内存与运行方式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 37,800 published benchmark results, wi
> L7: updated 2026-11-14 09:19 UTC · 910 models · scores combine 576 benchmarks · how it works · benchmark your machine · 

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-27", "2026-11-30"]
    y-axis "stars" 36 --> 54
    line [42, 43, 44, 45, 37, 49, 51, 52, 53, 53]
```

2026-10-28 42 → 2026-11-30 53（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a0720638ae4f` · [字段定义](../../DATASET.md)*
