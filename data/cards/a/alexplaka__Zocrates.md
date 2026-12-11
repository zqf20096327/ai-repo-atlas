# alexplaka/Zocrates

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/alexplaka/Zocrates) · [官网](https://alexplaka.github.io/Zocrates/) · 个人维护 · 中文 README

**Zotero 本地多 Agent 科研助手：基于个人文献库做可溯源问答**

以 Zotero 插件形式运行的本地优先 agentic 研究助手，将个人文献库（PDF、标注、笔记、元数据）转为可对话的研究伙伴。后端为 FastAPI 上运行的 Google ADK 多 Agent 工作流，提供结构感知分块与无向量化 ToC 阅读的混合检索、cross-encoder 重排、逐处出现级声明核验与两级来源报告、句子级归属、图表视觉裁剪、文献关系可视化，以及 OpenAlex/Unpaywall/Crossref 在线发现与一键导入。提供三种使用模式：Zotero 内嵌侧边栏、导出 Markdown 知识包供编码 Agent 直接探索、本地 stdio MCP 桥接外部助手。要求 Python 3.12+ 与 Zotero 10.0.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐出现级 AI 声明核验与两级来源报告（Cited / Other Considered）
- 结构感知分块 + 无向量化 ToC 章节阅读的双通道检索
- 本地 stdio MCP 桥，向 Claude Desktop/Cursor 等暴露 4 个检索工具
- 复制 zocrates-data 目录即可跨设备迁移，零重建索引

## 适用场景

- 在自己的 Zotero 文献库上做带出处的问答与综述
- 让 Cursor/Claude Code 等编码 Agent 通过 MCP 检索整库文献
- 检索库外文献并一键导入开放获取 PDF

## 场景标签

`多智能体` `RAG` `科研工具` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **An Agentic Research Assistant for Zotero**
> L26: * **🤖 Autonomous Multi-Agent Dynamic Orchestration**: Powered by Google ADK dynamic workflows (`@node`), featuring 
> L86: * **Standards-Compliant MCP Bridge**: Implements Anthropic's open Model Context Protocol (MCP) over `stdio` (`pytho

## 星数曲线

```mermaid
xychart-beta
    title "alexplaka/Zocrates 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2650d6c1b2af` · [字段定义](../../DATASET.md)*
