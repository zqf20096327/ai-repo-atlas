# jakemanger/whatmodel

⭐ 66 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jakemanger/whatmodel) · [官网](https://whatmodel.sh) · 个人维护

**面向本地/云端选型者的 AI 模型排行榜，按统一分数排名**

whatmodel 是一个开放的 AI 模型排行榜：汇总 46,486 条已发布基准测试结果，为 982 个模型计算统一分数，并附价格、运行所需内存和获取途径。覆盖文本、图像、视频、语音合成、语音识别等类别；支持按 Mac/Linux/Windows 的内存与显存通过 curl 命令过滤可用模型，并提供 ASCII 图表与交互式站点。内容以数据清单形式呈现，模型分数依赖各基准集的可比性，无共享分数尺度的模型标记为 not yet calibrated。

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

- 汇总 46,486 条基准结果，对 982 个模型给出统一分数
- 支持按 Mac/Linux/Windows 内存与显存过滤可运行模型
- 覆盖 llm、image、video、tts、stt 等多类别模型
- 提供 score vs price / memory 的图表与终端 curl 访问

## 适用场景

- 查看我的 Mac 内存能跑哪些本地模型
- 按价格对比 API 模型的分数再做选型
- 查找某个模型的价格、上下文长度和获取链接

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The open AI model leaderboard. Every model is ranked by one score built from 46,486 published benchmark results, wi
> L5: **llm** · image · video · tts · stt · decision

## 星数曲线

```mermaid
xychart-beta
    title "jakemanger/whatmodel 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 51 --> 67
    line [52, 53, 54, 55, 56, 59, 63, 64, 65, 66, 66]
```

2026-11-22 52 → 2026-12-21 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b50ea42fd12c` · [字段定义](../../DATASET.md)*
