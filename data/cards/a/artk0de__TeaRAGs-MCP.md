# artk0de/TeaRAGs-MCP

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/artk0de/TeaRAGs-MCP) · [官网](https://artk0de.github.io/TeaRAGs-MCP/) · 个人维护

**为 AI 编码代理提供代码库语义索引与图谱检索的 MCP 服务**

以 MCP 服务器形式向编码代理提供代码库智能层：语义索引、调用图导航、Git 历史信号、架构检测与项目词汇分析，共五层经同一 MCP 接口暴露。默认全本地运行，自动下载并启动 Qdrant，嵌入默认走 Ollama 本地模型，云嵌入可选。通过 npm 全局安装，提供面向 Claude Code、Codex、Cursor 等 MCP 客户端的接入说明。作者注明其收益观察并非对照实验，且优势因模型与代理环境而异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检索 + 调用图 + Git 历史三层联合查询，经 MCP 暴露
- 默认本地运行：Ollama 嵌入 + 自动启动 Qdrant，云嵌入可选
- 架构检测器与项目词汇分析（命名一致性、隐性共变）
- 所有权/作者信号用于推荐评审人

## 适用场景

- 让代理按自然语言定位代码并沿调用关系追踪影响面
- 变更前核查传递影响范围与需要验证的入口点
- 评审时检查命名是否符合项目既有词汇
- 复用相似实现前用修复历史判断风险

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  Codebase Intelligence layer for AI coding agents
> L25: over MCP — helping them find relevant code, investigate risks, and prepare
> L41: Cursor, ZCode, and other MCP clients are below. Qdrant downloads and starts

## 星数曲线

```mermaid
xychart-beta
    title "artk0de/TeaRAGs-MCP 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-20", "2026-12-09", "2026-12-11"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-12 31 → 2026-12-11 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `de22ba08b523` · [字段定义](../../DATASET.md)*
