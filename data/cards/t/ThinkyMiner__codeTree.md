# ThinkyMiner/codeTree

⭐ 31 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/ThinkyMiner/codeTree) · [官网](https://code-tree-website.vercel.app/) · 组织维护

**给编程 Agent 提供结构化代码理解的 MCP 服务器**

基于 tree-sitter 的 MCP 服务器，向编程 Agent 暴露 23 个工具：文件骨架与符号检索、引用/调用图/影响面分析、复杂度/死代码/克隆检测、符号搜索、数据流与污点分析、依赖图与 git 历史分析等，输出带行号的结构化结果以减少读取整文件的 token 消耗（自述约 25 倍缩减）。支持 10-11 种语言，无向量库、无嵌入模型、无配置文件，后台索引不阻塞 MCP 握手。经 claude mcp add 一条命令接入 Claude Code，亦提供 Cursor、VS Code、Windsurf、Claude Desktop 配置方法。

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

- 23 个 MCP 工具：骨架、符号、调用图、影响面、数据流、git 历史
- 基于 tree-sitter 的 AST 结构化输出，支持 10 种以上语言
- 无需向量库/嵌入模型/配置，约 1 秒启动，后台增量索引
- 支持 Claude Code、Cursor、VS Code、Windsurf、Claude Desktop 接入

## 适用场景

- 让编程 Agent 不读整个文件而是按符号精确提问
- 变更前评估符号的传递影响面
- 代码库接入时生成仓库概览与依赖图
- 检测死代码、重复函数并给出热点路径

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L10: codetree is an MCP server that gives coding agents structured code understanding via tree-sitter — so they ask prec
> L227: |`server.py`|FastMCP server — defines all 23 tools|

## 星数曲线

```mermaid
xychart-beta
    title "ThinkyMiner/codeTree 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-03 30 → 2027-01-01 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d7a80d47234f` · [字段定义](../../DATASET.md)*
