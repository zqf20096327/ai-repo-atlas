# VectifyAI/PageIndex

⭐ 40,882 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/VectifyAI/PageIndex) · [官网](https://pageindex.ai) · 组织维护

**开发者的无向量树索引 RAG 引擎：LLM 推理检索长文档**

以 Python SDK 形式提供的文档检索引擎：不建向量库、不做分块，而是从 PDF 版面提取层级树索引，由 LLM 以推理方式在树上检索并回答。提供本地与云两种模式，本地处理文本型 PDF，云托管扫描件与图像文档并支持框级引用。模型调用遵循 LiteLLM 命名，可指定不同提供商；亦可将检索工具接入已有的 agent 框架，或通过 MCP server 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,16 位贡献者
- 涨星:近 1 天 **+84**(自 20261016 起算)
- 安装:pypi 包 `pageindex` 月下载 117,984
- 平台:— · 协议:MCP

## 能力要点

- 树结构索引来自 PDF 版面提取，无需向量库与分块
- chat() 支持流式输出、页级与框级引用、多文档与多轮对话
- 可输出 OpenAI/Anthropic 协议格式的响应，并提供 agent 工具接入方式
- 本地/云双模式：云托管支持扫描件、多模态与 MCP server

## 适用场景

- 对财报、法律文书等长文档做可溯源的问答检索
- 在已有 agent 中挂载文档检索工具
- 从 PDF 按字段提取 JSON 结构化数据

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L43: <blockquote>PageIndex is a vectorless , reasoning-based RAG engine that mirrors how humans read , delivering tracea
> L74: **Have a Claude subscription?** PageIndex can use your subscription to call Claude models through Claude Code: usag

## 星数曲线

```mermaid
xychart-beta
    title "VectifyAI/PageIndex 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 39484 --> 41009
    line [39611, 40229, 40349, 40371, 40400, 40408, 40429, 40446, 40452, 40457, 40476, 40489, 40495, 40684, 40744, 40764, 40787, 40796, 40819, 40833, 40843, 40851, 40868, 40879, 40882, 40882]
```

2026-11-06 39,611 → 2026-12-06 40,882（+1,271）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `59bf5dd9acd7` · [字段定义](../../DATASET.md)*
