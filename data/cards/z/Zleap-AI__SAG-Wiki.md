# Zleap-AI/SAG-Wiki

⭐ 2,072 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Zleap-AI/SAG-Wiki) · [官网](https://sag-wiki.zleap.com) · 组织维护 · 中文 README

**给个人与 agent 用的本地文件知识库，快速索引、可溯源检索**

桌面端+CLI 知识库工具：对本地文件（Markdown、PDF、Office、EPUB、CHM）建索引并检索，索引与快速检索无需 LLM 调用；深度语义检索需配置决策模型，引用式问答需另配答案模型。核心是自研 SAG2 检索方法，检索结果可定位原文段落。通过 npm 分发 CLI，桌面版支持 macOS/Windows，Linux 可经浏览器访问 Web 服务；agent 侧提供 Skill 安装入口，支持 Claude Code、Codex、OpenCode。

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

- 索引与快速检索不调用 LLM，约 200ms 索引百万字符
- SAG2 证据检索，答案可点击引用回跳原文段落
- CLI 可独立于桌面运行，并提供 agent Skill 安装流程
- 数据源导入支持 Notion、飞书、语雀、钉钉文档、Claude Code 会话等

## 适用场景

- 把本地文档、笔记和代码目录变成可搜索的知识库
- 跨文件提问并核验答案对应的原文出处
- 让编程 agent 通过 CLI 访问同一份知识库
- 在 Linux 服务器上用浏览器访问文件检索服务

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16:  A lightweight knowledge base for people and agents. Index and search your local files without LLM calls, then ask 
> L64: SAG-Wiki runs on **SAG2, our original retrieval method**. It builds a local index without embeddings or LLM calls, 
> L126: SAG supports **Claude Code, Codex, and OpenCode**. The Skill includes CLI installation, configuration, project ind

## 星数曲线

```mermaid
xychart-beta
    title "Zleap-AI/SAG-Wiki 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1123 --> 2158
    line [1209, 1328, 1384, 1451, 1541, 1566, 1582, 1596, 1657, 1688, 1698, 1713, 1721, 1732, 1753, 1767, 1773, 1783, 1785, 1794, 1802, 1962, 2024, 2050, 2072]
```

2026-11-15 1,209 → 2026-12-14 2,072（+863）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9dfccac283ba` · [字段定义](../../DATASET.md)*
