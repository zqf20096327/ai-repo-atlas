# glowfin-dev/Glowfin

⭐ 48 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/glowfin-dev/Glowfin) · [官网](https://glowfin-dev.github.io/Glowfin/) · 组织维护

**本地代码库问答引擎：逐句引用并核验 file:line 出处**

面向开发者与编程 agent 的代码库问答引擎：对本地 checkout 建索引（tree-sitter 解析 + 符号表），一次问题经四种检索方式与本地重排后，由语言模型仅从摘录中作答，并对每句引用从磁盘重读核验，标注 verified/partly supported/not supported。提供 ask/chat/guide/tour/drift/check 等命令、MCP 服务器接入 Claude Code/Cursor 等 agent，以及 GitHub Action 在 PR 上检测文档漂移。除模型调用外全部本地运行，无 GPU 与 PyTorch 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每句答案附 file:line 引用并由本地模型核验标注
- 四种检索方式并行 + 两个本地重排模型，仅 CPU 运行
- glowfin mcp 将检索与核验暴露给 Claude Code/Cursor 等 MCP 客户端
- 文档漂移检测可在 PR CI 中运行并导出 SARIF

## 适用场景

- 接手陌生代码库时获取带出处核验的导览与问答
- 在 PR 中自动检测文档与代码不一致的地方
- 通过 MCP 让编程 agent 调用经过核验的代码检索与事实核查
- 配合 Ollama 在完全离线环境下使用

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L35: - **Answers come from your checkout, not from memory.** Glowfin searches the code you have on disk,
> L38: - **Every sentence is checked.** Each citation is re-read from disk before you see it, and local
> L88: your checkout ─► index ─► search ─► language model ─► check ─► answer with citations

## 星数曲线

```mermaid
xychart-beta
    title "glowfin-dev/Glowfin 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 29 --> 49
    line [30, 32, 34, 44, 47, 48, 48]
```

2026-12-17 30 → 2026-12-25 48（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `39d5566e5eb9` · [字段定义](../../DATASET.md)*
