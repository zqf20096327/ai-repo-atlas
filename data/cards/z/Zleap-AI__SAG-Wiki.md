# Zleap-AI/SAG-Wiki

⭐ 2,229 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Zleap-AI/SAG-Wiki) · [官网](https://sag.wiki) · 组织维护 · 中文 README

**面向个人与 agent 的本地知识库：索引检索文档并溯源问答**

本地文件知识库工具：将文件夹建立索引（索引与检索不调用 LLM），提供快速搜索、SAG2 证据检索与带引用的问答，可点击引用查看原文段落。桌面端基于 Tauri/Svelte，支持 PDF/Office/EPUB/CHM 转换，图像识别与音视频转录为按需下载的可选组件；另提供 Rust 编写的 CLI，可独立于桌面运行，并配有面向 Claude Code、Codex、OpenCode 的 Skill 安装入口。快速检索无需 API key，深度检索与问答需配置决策模型与回答模型。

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

- 索引与检索不调用 LLM，无需单独数据库
- SAG2 证据检索，答案可点击引用定位原文段落
- CLI 可独立运行并提供 Claude Code/Codex/OpenCode 的 Skill 安装
- 可导入 Notion/飞书/语雀/GitHub 等在线数据源

## 适用场景

- 把本地文档和笔记变成可搜索的知识库
- 跨文件提问并核对答案引用的原文
- 让编码 agent 直接查询同一份知识库
- 将 Markdown 文件夹发布为带 RSS 的网站

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16:  A lightweight knowledge base for people and agents. Index and search your local files without LLM calls, then ask 
> L45: - **Fast:** index a million characters in approximately **200 ms**, with no LLM calls for indexing or retrieval.
> L70: SAG-Wiki runs on **SAG2, our original retrieval method**. It builds a local index without embeddings or LLM calls, 

## 星数曲线

```mermaid
xychart-beta
    title "Zleap-AI/SAG-Wiki 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1533 --> 2292
    line [1596, 1657, 1688, 1698, 1713, 1721, 1732, 1753, 1767, 1773, 1783, 1785, 1794, 1802, 1962, 2024, 2050, 2072, 2102, 2147, 2153, 2184, 2192, 2197, 2206, 2220, 2229]
```

2026-11-24 1,596 → 2026-12-23 2,229（+633）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `051d5f6a669a` · [字段定义](../../DATASET.md)*
