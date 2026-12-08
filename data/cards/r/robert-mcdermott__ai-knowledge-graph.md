# robert-mcdermott/ai-knowledge-graph

⭐ 3,145 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/robert-mcdermott/ai-knowledge-graph) · [官网](https://robert-mcdermott.medium.com/from-unstructured-text-to-interactive-knowledge-graphs-using-llms-dd02a1f71cd6) · 个人维护

**把文档转成可探索、问答、修订的知识图谱的工具**

读取用户文档，通过用户配置的 LLM 端点抽取带来源引用的实体与关系，生成交互式 HTML 图谱；支持命令行集合管理、本地 Web 服务器预览/修订/聊天（graph-serve），以及作为 MCP 服务器供 Claude Code/Claude Desktop 查询集合。提供证据校验机制（--strict-evidence、--verify 二次核验）、导出 CSV/GraphML/Cypher/Obsidian。安装依赖 Python 3.11+ 与 uv；本地服务器无认证，仅面向个人本机使用；PDF/DOCX 需安装额外 extras，扫描版需先 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取的每条声明链接到源文段落，支持 --strict-evidence 与 --verify 二次核验
- graph-mcp 作为 MCP 服务器供 Claude 类 agent 检索集合、追溯引用
- 支持本地模型端点（OpenAI 兼容 chat/completions URL）与 api_key 环境变量
- 导出 JSON/CSV/GraphML/Cypher/Obsidian vault 及可离线浏览的 HTML story

## 适用场景

- 把论文或笔记整理成可检索引用的知识图谱
- 在 Claude Desktop 里问答自己的文档集合并查看出处
- 生成可离线分享的交互式图谱故事页面

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: Turn documents into a knowledge map you can explore, question, correct, and grow. Use your choice of LLM, keep your 
> L107: Extraction first gives the model labeled passages and then checks its returned source IDs against those passages. 

## 星数曲线

```mermaid
xychart-beta
    title "robert-mcdermott/ai-knowledge-graph 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3134 --> 3147
    line [3135, 3137, 3138, 3137, 3138, 3139, 3141, 3142, 3143, 3144, 3146, 3145, 3144, 3145, 3144, 3145, 3145]
```

2026-11-08 3,135 → 2026-12-08 3,145（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6e477adfe798` · [字段定义](../../DATASET.md)*
