# Zleap-AI/SAG-Wiki

⭐ 1,962 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Zleap-AI/SAG-Wiki) · [官网](https://sag-wiki.zleap.com) · 组织维护 · 中文 README

**面向个人与 agent 的本地知识库：索引本地文件并溯源问答**

基于 Rust + Tauri + Svelte 的桌面知识库与 CLI：将本地文件夹（Markdown、PDF、Office、EPUB、CHM 等）建成本地索引，索引与检索过程不调用 LLM；其 SAG2 检索方法使用 Jev 证据评分与查询时扩展定位支撑段落。生成回答需另行配置答案模型与 API key。提供 macOS/Windows 桌面应用、npm 安装的 CLI 及 Web 服务模式（Linux 浏览器访问），可通过 Skill 供 Claude Code、Codex、OpenCode 等编码 agent 访问同一知识库，回答带引用并高亮原文段落。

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

- 本地索引约每百万字符 200ms，索引与检索不调用 LLM
- SAG2 证据检索：回答可点击引用定位到原文段落
- CLI 可脱离桌面独立运行，并提供可安装到各 agent 的 Skill
- 支持导入 Claude Code、Evernote、Notion、飞书、语雀、RSS 等数据源

## 适用场景

- 把本地文档、笔记和代码建成可搜索的知识库
- 跨文件提问并核对答案引用的原文出处
- 给编码 agent 配一个共享的项目知识库
- 在 Linux 服务器上用浏览器访问文档检索服务

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16:  A lightweight knowledge base for people and agents. Index and search your local files without LLM calls, then ask 
> L64: SAG-Wiki runs on **SAG2, our original retrieval method**. It builds a local index without embeddings or LLM calls, 
> L126: SAG supports **Claude Code, Codex, and OpenCode**. The Skill includes CLI installation, configuration, project ind

## 星数曲线

```mermaid
xychart-beta
    title "Zleap-AI/SAG-Wiki 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1021 --> 2047
    line [1106, 1174, 1190, 1209, 1328, 1384, 1451, 1541, 1566, 1582, 1596, 1657, 1688, 1698, 1713, 1721, 1732, 1753, 1767, 1773, 1783, 1785, 1794, 1802, 1962, 1962]
```

2026-11-12 1,106 → 2026-12-11 1,962（+856）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c9e41ad68e8e` · [字段定义](../../DATASET.md)*
