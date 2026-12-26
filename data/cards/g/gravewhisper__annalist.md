# gravewhisper/annalist

⭐ 4 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gravewhisper/annalist) · [官网](https://gravewhisper.github.io/annalist/) · 个人维护 · 中文 README

**把 epub 小说读成防剧透 wiki，逐章解锁内容**

面向小说读者的 Python 工具：将 epub 拆章后让 LLM 以初读者视角逐章阅读，记录人物、地点、关系、事实引文与悬念，生成带时间轴的静态 wiki。每条条目标注首次出现的章节，章节滑块只显示已读部分，并有测试与引文校验防止泄漏。支持 Claude Code、Anthropic API 或任何 OpenAI 兼容后端，仅用 Python 标准库实现，23 个可断点续跑的阶段，本地起服务在 localhost:8000 浏览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条事实带原文引文，代码校验引文确实存在于章节文本
- 章节滑块按已读进度隐藏后续内容，并有逐章渲染测试防泄漏
- 支持 Claude CLI/Anthropic API/OpenAI 兼容服务器三种后端
- 构建可断点续跑，重跑复用已保存的回复不重复计费

## 适用场景

- 边追长篇小说边维护一本不剧透的人物地点百科
- 读完某章后查看该章之前的角色关系图谱与家族树
- 为读书会生成带原文引文佐证的角色档案

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L8: **Turn an epub novel into a spoiler-safe wiki.** An LLM reads the book one chapter at a time, as a first-time reader
> L26: - **Any model.** Claude Code (the default), the Anthropic API, or any OpenAI-compatible server. Python standard lib

## 星数曲线

```mermaid
xychart-beta
    title "gravewhisper/annalist 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1c0271f8b359` · [字段定义](../../DATASET.md)*
