# marcoaapfortes/Mantic.sh

⭐ 551 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/marcoaapfortes/Mantic.sh) · [官网](https://www.npmjs.com/package/mantic.sh) · 个人维护

**面向 AI agents 的本地代码搜索引擎，按意图返回相关文件**

以 CLI 与 MCP 服务器两种形式运行：对仓库文件做意图识别、路径结构匹配与结构化评分，返回带置信度与 token 估算的排序文件列表；支持语义重排序（本地 embeddings）、符号定义/引用查找、影响分析与跨会话上下文记忆。完全本地运行、无数据外发。作为 MCP 服务器可接入 Claude Desktop、Cursor、VS Code 等客户端。需要 Node.js 20.9+，README 自述在 10 万+ 文件仓库存在速度权衡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器接入 Claude Desktop/Cursor/VS Code，提供 8 个搜索与会话工具
- 本地 embeddings 语义重排序与 Tree-sitter 代码智能（定义/引用）
- 会话模式记录已查看文件并加权，搜索模式可提交 git 共享
- 纯本地运行，零数据外发

## 适用场景

- 让 AI agent 在写代码前自动检索相关上下文
- 按意图定位代码（如支付逻辑在哪个文件）
- 代码评审中查看改动影响范围
- monorepo 中查找符号定义与所有引用

## 场景标签

 · 领域:开发者工具/代码检索

## 证据(README 行号)

> L11: Mantic is a **context-aware code search engine** that prioritizes **relevance over raw speed**. After testing acros
> L167: Mantic works as an MCP (Model Context Protocol) server for Claude Desktop, Cursor, VS Code, and other MCP-compatib
> L45: Mantic is an infrastructure layer designed to remove unnecessary context retrieval overhead for AI agents. It infer

## 星数曲线

```mermaid
xychart-beta
    title "marcoaapfortes/Mantic.sh 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 550 --> 553
    line [552, 551, 552, 551, 551]
```

2026-12-03 552 → 2027-01-02 551（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `af96619727b8` · [字段定义](../../DATASET.md)*
