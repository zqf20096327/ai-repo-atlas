# ARTESHMAN/meridian-academic-os

⭐ 3 · Python · 推送 2026-12-27 · [GitHub](https://github.com/ARTESHMAN/meridian-academic-os) · 个人维护 · 中文 README

**面向 AUT 学生的学业规划平台：LMS 同步+排程优化+AI 助手**

为 Amirkabir University of Technology 学生构建的全栈学业管理应用：只读接入课程 Moodle LMS，同步作业与截止日期；内置 Google OR-Tools CP-SAT 确定性排程引擎，按硬约束与多目标权重生成学习计划；提供拖拽式日历、截止日期风险分析与自然语言 AI 助手（带确认门槛）。提供 Windows 安装包、Deb/Pacman 包与 Android APK，也可从源码启动 Web 版。AI 助手默认无需外部 API key，可选接入 Gemini、OpenAI 兼容接口或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 Moodle LMS 集成，SHA-256 差异检测新作业与截止日期变更
- Google OR-Tools CP-SAT 确定性排程引擎，多目标优化与 What-If 模拟
- AI 助手零 API key 可用，敏感操作前显示确认卡片
- 支持 Windows/Deb/Arch 安装包与 Android 独立 APK

## 适用场景

- 同步 AUT 课程作业并自动生成学习计划
- 用自然语言更新可用时间并调整日程
- 考前进入复习模式重新规划任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # Meridian — AI-Powered Academic Assignment & Planning Platform
> L3: Meridian is a full-stack academic operating system built for Amirkabir University of Technology (`https://courses.au
> L53:  - Works out-of-the-box with zero external API keys; optionally connects to Gemini, OpenAI-compatible APIs, or loca

## 星数曲线

```mermaid
xychart-beta
    title "ARTESHMAN/meridian-academic-os 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `84bce097f4d4` · [字段定义](../../DATASET.md)*
