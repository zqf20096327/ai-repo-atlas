# Zleap-AI/SAG-Wiki

⭐ 2,240 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Zleap-AI/SAG-Wiki) · [官网](https://sag.wiki) · 组织维护 · 中文 README

**面向个人与 Agent 的轻量本地知识库，免 LLM 调用建索引与检索**

Rust + Tauri + Svelte 构建的桌面/CLI 知识库：添加本地文件夹后建立索引并检索，索引与检索不调用 LLM，支持带引用溯源的问答、Markdown 编辑与关系浏览。1.0.0 加入网站发布（Markdown 转 RSS 站点）、订阅离线保存与 Discover 浏览。数据源可导入 Notion、飞书、钉钉文档、语雀、GitHub 等。检索依赖其自研 SAG2 方法（Jev 证据打分 + 查询期扩展），深度检索与问答需配置决策模型/回答模型；macOS/Windows 提供安装包，CLI 经 npm 分发，可在 Linux 浏览器模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAG2 检索：建索引与检索均无需 LLM 调用，百万字符约 200ms
- 问答附引用，可点击查看原文出处段落
- 为 Claude Code、Codex、OpenCode 提供 Skill 与 CLI 接入
- PDF/Office/EPUB/CHM 开箱转换，OCR 与音视频转写为可选组件

## 适用场景

- 把本地文档、笔记、代码文件夹变成可搜索的知识库
- 让编码 Agent 通过 CLI 检索项目知识并带出处回答
- 将 Notion/飞书/语雀等在线内容定期同步到本地检索
- 把 Markdown 文件夹发布成带 RSS 的网站

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16:  A lightweight knowledge base for people and agents. Index and search your local files without LLM calls, then ask 
> L70: SAG-Wiki runs on **SAG2, our original retrieval method**. It builds a local index without embeddings or LLM calls, 
> L132: SAG supports **Claude Code, Codex, and OpenCode**. The Skill includes CLI installation, configuration, project ind

## 星数曲线

```mermaid
xychart-beta
    title "Zleap-AI/SAG-Wiki 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1599 --> 2298
    line [1657, 1688, 1698, 1713, 1721, 1732, 1753, 1767, 1773, 1783, 1785, 1794, 1802, 1962, 2024, 2050, 2072, 2102, 2147, 2153, 2184, 2192, 2197, 2206, 2220, 2229, 2240]
```

2026-11-25 1,657 → 2026-12-24 2,240（+583）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `db678dbb791c` · [字段定义](../../DATASET.md)*
