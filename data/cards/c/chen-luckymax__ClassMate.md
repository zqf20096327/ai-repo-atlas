# chen-luckymax/ClassMate

⭐ 219 · Python · 推送 2026-12-25 · [GitHub](https://github.com/chen-luckymax/ClassMate) · 个人维护 · 中文 README

**本地优先的 AI 陪学工具：桌宠陪看课、做溯源笔记与错题复盘**

由 PySide6 桌面小页、本地 FastAPI（8788 端口）与 React/Vite 网页课堂组成的学习工具：视频/课程导入后经字幕解析或本地 faster-whisper 转写、切节、抽帧、OCR 审图生成可溯源课堂笔记，支持划词提问、本节讲解、知识小测、错题复盘队列与专注计时统计。笔记生成需在 .env 配置 OpenAI-compatible 的 LLM 地址与 API key；桌面端依赖 PySide6-Essentials 与 uiautomation，早期 Streamlit/Tk 界面已退出日常入口仅作兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频/课程→可溯源课堂笔记→讲解与练习→错题复盘的完整流水线
- PySide6 桌宠小页：2.5D 立绘、划词提问、语音输入、番茄与专注统计
- 本地 faster-whisper 转写无字幕视频，支持 GPU（setup.ps1 -Gpu）与 CPU 回退
- 三种产出类型（course/meeting/training）通过 --scenario 切换骨架

## 适用场景

- 把 B 站或本地课程视频整理成带时间戳的课堂笔记
- 边看课边向 AI 助教提问不懂的段落并生成练习
- 用错题本和知识小测安排复习，统计专注时长

## 场景标签

`知识库管理` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: > 一个本地优先的 AI 陪学工具：桌面“小页”陪你看课、划词提问、做一题和小测，网页课堂把课程、笔记、复盘与学习统计连成一条线。
> L10: 当前主线是 **P6.3 实测整改版**（2026-12-20）。日常入口已经切到 **PySide6 桌面小页 + 本地 FastAPI（8788）+ React/Vite 网页课堂**：

## 星数曲线

```mermaid
xychart-beta
    title "chen-luckymax/ClassMate 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 58 --> 233
    line [86, 72, 79, 108, 176, 186, 219, 219]
```

2026-12-21 86 → 2027-01-02 219（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f32daef0cc14` · [字段定义](../../DATASET.md)*
