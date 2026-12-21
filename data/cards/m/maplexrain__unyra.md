# maplexrain/unyra

⭐ 164 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用：把问题变成可持续生长的知识文档**

基于 Electron/React/TypeScript 的桌面学习应用：用户输入想理解的问题，导师智能体生成大纲与知识节点图，四角色智能体团队（导师/助理/测验/设计）在沙箱中调用文档、节点、考试、网页等工具，产出教学文档、交互课堂与试卷。数据（用户、文档、对话）以 YAML/JSON 存本地，模型请求仅发往用户配置的服务商。目前仅提供 Windows 10/11 x64 安装包，模型与 TTS/STT/OCR 能力需自行配置 API 或本地服务。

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

- 四角色智能体团队分工：教学、调度、测验、课件设计，工作层任务可后台运行
- 目标→大纲→节点→文档结构，节点依赖成图，概念可被多节点复用
- 本地优先：数据为本地 YAML/JSON 文件，API 密钥留在本机，模型请求经主进程代理并限白名单地址
- 支持 DOCX/EPUB 编辑阅读、KaTeX/Mermaid/函数绘图渲染、PDF OCR 标注与视频字幕摘要

## 适用场景

- 把一个问题展开成长期系统学习的大纲树与课程文档
- 精读 PDF、网页、视频并生成笔记与讲解
- 生成可反复重考的试卷并按错误历史安排练习
- 阅读代码库或排查报错等一次性学习任务

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L29: - **AI writes directly**. Agents use the single `execute` tool to call document, node, exam, web, and other APIs in
> L131: - Only three kinds of requests leave the machine: model/capability requests to your configured providers, anonymou

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 137 --> 166
    line [139, 140, 143, 145, 147, 148, 150, 156, 157, 158, 162, 163, 164, 164]
```

2026-11-22 139 → 2026-12-21 164（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `571a03a6b0e5` · [字段定义](../../DATASET.md)*
