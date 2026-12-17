# depalmar/Spotlight

⭐ 5 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/depalmar/Spotlight) · 个人维护

**面向求职者的 AI 求职平台：匹配打分并定制简历与求职信**

自托管求职情报平台：抓取职位列表（URL/HTML 粘贴或定时搜索/ATS 源），按远程政策、岗位匹配、公司健康度、薪酬加权打 0-100 分，并生成定制简历、求职信、面试题与模拟面试对话。技术栈为 React 前端 + FastAPI + SQLite，支持 Anthropic/Gemini/OpenAI/Ollama 四种 AI 提供方。数据与 API key 均留在本地机器（gitignore 处理），提供 Chrome 扩展一键收藏职位、演示种子数据与 doctor.py 自检脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 职位 0-100 加权打分，自定义评分预设切换时不调用 AI
- 生成定制简历、求职信、面试题与模拟面试反馈
- 支持本地 Ollama，提供 Brave/Tavily/Serper 可插拔搜索与公司情报增强
- 直接对接 Greenhouse/Lever/Ashby/Workday ATS 职位源

## 适用场景

- 按个人档案为职位列表打分排序
- 针对具体岗位生成定制简历和求职信
- 用模拟面试和复盘功能准备真实面试
- 通过 Chrome 扩展收藏招聘页面并追踪投递流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: AI-powered job search intelligence platform. Ingests job listings, scores them against your profile, and generates t
> L13: - **Resume Tailoring** -- AI generates tailored summaries, priority skills, talking points, and application strateg
> L24: - **Multiple AI Providers** -- Anthropic Claude, Google Gemini, OpenAI GPT, Ollama (local)

## 星数曲线

```mermaid
xychart-beta
    title "depalmar/Spotlight 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2026-12-17 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0f0e41646e05` · [字段定义](../../DATASET.md)*
