# kenqia/bilibili-drum-score-to-pdf

⭐ 66 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/kenqia/bilibili-drum-score-to-pdf) · [官网](https://drum.kenqia.top) · 个人维护 · 中文 README

**给鼓手：把B站滚动鼓谱视频整理成可打印A4 PDF**

面向鼓手的网页工具与配套命令行：粘贴B站滚动鼓谱视频链接，自动跟踪滚动画面逐行拼接、去除重叠、按重复段保留结构，排版为A4 PDF供预览和下载。网页版免费、无需注册，任务24小时后删除，不支持需登录或含♥标记的作者拒绝视频。仓库另含独立的AI Agent Skill供Codex等视觉Agent逐页处理。命令行纯图像处理、不调用AI模型，需Python 3.12+及ffmpeg、pdftoppm等依赖，不提供MIDI转换或重新打谱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整行拼接：自动跟随滚动，重叠部分只保留一次
- 按A4排版，不切行、统一缩放，下载前可逐页预览
- UP主可在简介放♥符号声明拒绝被整理
- 另提供独立AI Agent Skill，可由视觉Agent逐页交付并可选重绘

## 适用场景

- 练歌前把B站滚动鼓谱视频一次性转成可打印PDF
- 把谱子放上谱架或平板分页阅读
- 用命令行处理本地视频文件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L91: |Python 命令行与网站|`src/drum_score/`|网站 drum.kenqia.top 的源码。纯图像处理，不调用 AI 模型。支持本地视频。|
> L92: |AI Agent Skill|`skills/bilibili-drum-score-to-pdf/`|给 Codex 等视觉 Agent 使用，可由 Agent 逐页查看后交付，并支持可选重绘。|

## 星数曲线

```mermaid
xychart-beta
    title "kenqia/bilibili-drum-score-to-pdf 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-11"]
    y-axis "stars" 49 --> 67
    line [50, 51, 52, 54, 55, 56, 57, 58, 59, 61, 62, 63, 64, 66, 66]
```

2026-11-12 50 → 2026-12-11 66（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `46f60262fbd2` · [字段定义](../../DATASET.md)*
