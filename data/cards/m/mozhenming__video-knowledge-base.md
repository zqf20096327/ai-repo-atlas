# mozhenming/video-knowledge-base

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/mozhenming/video-knowledge-base) · [官网](https://github.com/youxicat-QAQ/video-knowledge-base/releases/latest) · 个人维护 · 中文 README

**把抖音/B站/YouTube 收藏视频变成可检索可问答的本地知识库**

本地优先的自托管视频知识库：粘贴链接或整夹批量采集抖音、B站、YouTube 收藏，AI 自动生成摘要、提取关键词、推荐分类，生成 Markdown 文档镜像并向量化入库。检索侧提供向量+关键词混合召回、双库架构、知识图谱与全文搜索；问答侧提供带 [n] 引用溯源的 RAG 问答、深度思考模式与 0token 零成本直出。前端 Vue 3，后端 Flask+SQLite，支持 MCP 暴露给 Claude Code 等 AI 助手，Windows 提供安装包，源码需 Python 3.12+。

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

- 多平台一键采集：抖音/B站/YouTube 收藏夹批量导入，Cookie 登录态自动维护
- AI 增强：自动摘要、5-15 个关键词提取、分类推荐
- 语义搜索+双库架构+知识图谱，RAG 问答带引用溯源
- MCP 集成暴露给 AI 助手（Claude Code 等），一键 zip 备份导出

## 适用场景

- 管理网课/教程视频收藏，用自然语言搜索定位
- 基于自己的收藏内容做带引用溯源的问答
- 可视化知识点之间的实体关联做主题复习
- 在本地跑通一套视频 RAG 流程

## 场景标签

`RAG` `语义搜索` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L20: 刷了 500+ 个收藏视频，想找的时候翻不到？视频知识库帮你把**抖音/B站/YouTube** 的视频收藏一键采集、AI 增强、向量化入库——用自然语言就能搜到、问到、学到。
> L67: - **RAG 问答**：基于你的收藏内容精准回答

## 星数曲线

```mermaid
xychart-beta
    title "mozhenming/video-knowledge-base 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df692dea9366` · [字段定义](../../DATASET.md)*
