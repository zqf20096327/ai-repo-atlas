# papersgpt/papersgpt-for-zotero

⭐ 2,731 · JavaScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/papersgpt/papersgpt-for-zotero) · [官网](https://www.papersgpt.com) · 组织维护

**面向 Zotero 用户的 AI 科研代理插件：深度研究、全库检索与多 PDF 问答**

以 .xpi 插件形式安装到 Zotero 的 AI 研究工具，核心是 Deep Research 代理模式（plan→search→read→verify→write 循环），在本地索引上执行多步文献调查并输出带可点击引证的报告。其他功能包括单/多 PDF 问答、全库自然语言检索、订阅 arXiv/PubMed 等来源的 Literature Radar、夜间批量阅读的 AutoPilot。PDF 解析、索引与检索全部本地执行；支持 30+ 云端模型、内置本地模型、Ollama 或自定义 OpenAI 兼容端点。需 Zotero 7-10，暂不面向中国大陆与欧盟地区提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Deep Research 代理模式：规划步骤、对本地库执行、迭代并写出带引证的报告
- 本地全库索引：10,000 PDF 规模平均查询 19.5 ms，解析/索引/检索 100% 本地
- 三种本地 LLM 接入方式：内置模型一键下载、自定义 OpenAI 兼容端点、Ollama
- 内置 Zotero MCP Server，供 Claude Desktop、Cursor 等客户端访问文献库

## 适用场景

- 让代理在整 Zotero 文献库中做专题综述并生成带引证的初稿
- 对整个文献库提问而非仅当前打开的论文
- 订阅研究方向，跟踪 arXiv/PubMed 等来源的新论文
- 夜间批量阅读上百篇文献，结果结构化存入 Zotero 笔记

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **PapersGPT** is a professional AI research tool for Zotero. Its newest capability, **Deep Research**, turns PapersG
> L22: |**What it is**|Professional AI research agent and plugin for Zotero — Deep Research agents that plan and execute m

## 星数曲线

```mermaid
xychart-beta
    title "papersgpt/papersgpt-for-zotero 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2701 --> 2734
    line [2703, 2706, 2708, 2709, 2713, 2714, 2713, 2714, 2716, 2720, 2722, 2723, 2724, 2726, 2729, 2731, 2732, 2731, 2731]
```

2026-11-12 2,703 → 2026-12-11 2,731（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `20926b612b51` · [字段定义](../../DATASET.md)*
