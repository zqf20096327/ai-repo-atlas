# maplexrain/unyra

⭐ 163 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用：把问题变成可管理的知识节点**

Electron 桌面应用，将想理解的问题转化为目标，由四个角色组成的 agent 团队（导师、助手、测验、设计）生成大纲、知识节点、教学文档与考试。文档支持公式、图表、交互组件；数据以本地 YAML/JSON 文件存储，模型请求仅发往用户配置的服务商。安装包目前面向 Windows 10/11 x64，从 Releases 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个角色的 agent 团队：角色层对话、工作层在独立上下文执行任务
- 目标→大纲→节点→文档的学习结构，节点依赖构成图
- 本地优先：数据存为本地 YAML/JSON，API key 留在本机
- 支持 MCP 服务器与 SKILL.md 格式技能扩展

## 适用场景

- 围绕一个问题展开系统性长期学习
- 一次性任务如「读懂这个代码库」或「解释这个报错」
- 生成可重考的考试并用 AI 撰写错题讲解
- 阅读 PDF/网页/视频并做标注与笔记

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L119: - **Models**: DeepSeek is the default; built-in providers include DeepSeek, Kimi, Zhipu GLM, Alibaba Cloud Bailian
> L31: - **Local-first**. Users, goals, documents, conversations, and attachments live on your machine; model requests go 

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 133 --> 165
    line [135, 137, 138, 139, 140, 143, 145, 147, 148, 150, 156, 157, 158, 162, 163, 163]
```

2026-11-19 135 → 2026-12-18 163（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8a64c213f029` · [字段定义](../../DATASET.md)*
