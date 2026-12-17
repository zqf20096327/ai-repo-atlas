# HimanshuMohanty-Git24/gitaviswa

⭐ 168 · Cypher · MIT · 推送 2026-12-08 · [GitHub](https://github.com/HimanshuMohanty-Git24/gitaviswa) · [官网](https://gitaviswa.vercel.app) · 个人维护

**以知识图谱呈现《薄伽梵歌》的离线阅读与 RAG 问答应用**

将《薄伽梵歌》700 余偈构建为可视化知识图谱的 Next.js 应用：3D 图谱浏览 18 章与概念关系、逐偈阅读 6 个传统的 20 部注疏（梵文/天城体/IAST 等多文种）、诵读播放器与本地日志（IndexedDB 存储）。问答（Ask）在浏览器内检索图谱子图并高亮出处，引用可点击；可选接入语言模型生成带引用的回答，或下载小型开源模型在本地运行（WebGPU 加速），并对引用进行校验、不可靠时回退到纯图谱作答。除 AI 生成文本外全部功能可离线使用，无需账号。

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

- 3D 图谱覆盖全部章节偈颂，支持最短路径查找与 Louvain 社区着色
- 6 个传统 20 部注疏并排对比，支持词干级联动高亮
- Ask 检索在浏览器内完成，回答附可点击引用，无密钥时可从图谱直接作答
- 可选本地运行小型开源模型，离线可用且不外传输入

## 适用场景

- 按章节或概念探索《薄伽梵歌》的义理脉络与偈颂关联
- 并排对比不同传统的注疏并聆听诵读
- 用自己的 API 密钥对经文内容做带出处的提问
- 无网络环境下阅读经文、注疏并记录个人笔记

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L30: Ask in your own words. GitaViśva finds the verses and ideas that fit, lights them up in the graph, and, if you conn
> L134: This step is optional. Without it, everything except AI-written text still works: the graph, the reader, commentar
> L136: The simplest way needs no key at all: **In this browser** downloads a small open model once (about 250 MB to 1.1 G

## 星数曲线

```mermaid
xychart-beta
    title "HimanshuMohanty-Git24/gitaviswa 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 107 --> 172
    line [112, 114, 115, 118, 120, 123, 126, 132, 137, 138, 139, 143, 146, 148, 149, 150, 154, 157, 160, 163, 165, 167, 167]
```

2026-11-18 112 → 2026-12-17 167（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cb64e180a25c` · [字段定义](../../DATASET.md)*
