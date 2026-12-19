# Nurysso/eulix

⭐ 26 · Rust · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/Nurysso/eulix) · [官网](https://nurysso.github.io/eulix-site/) · 个人维护

**本地代码结构索引与 MCP 服务：供开发者与 AI 代理查询调用图**

在本地为仓库建立符号、作用域与调用图索引，通过 MCP 服务向 Claude Code、Cursor、Cline 等客户端提供 callers/callees、definition、trace、search、query 五类工具，返回带 file:line 引用与 complete 标记的预算化回答。纯结构索引（EHNAS）无需 GPU、模型或网络，热查询低于 20ms；可选 ETIYA 嵌入引擎补充语义召回。亦提供浏览器调用图可视化（vizeulize）、终端问答（chat，可接 Ollama/LM Studio/vLLM）与 LSP 集成。提供 Linux/macOS/Windows 安装脚本，ARM/Intel 平台需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析仓库生成调用图，回答谁调用某函数、A 如何到达 B 等结构问题并标注答案是否完整
- MCP 工具输出预算化（约 110 token 的 callers 回复），README 称可降低 agent token 成本
- EHNAS 引擎无神经网络模型、MCP 服务内存低于 90MB、代码不出本机
- 查询级联策略（multi-hop/开放检索/锚定/词法）与按项目的符号记忆

## 适用场景

- 让 AI 代理在不熟悉的代码库上快速回答调用关系与跨文件路径问题
- 在本地浏览器中交互式浏览与搜索调用图
- 为编辑器提供定义、引用与调用层次（eulix-lsp）
- 用本地模型在终端直接问答代码库问题

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14:  Works with Claude Code, Cursor, Windsurf, Cline, Continue, LM Studio and other MCP clients.
> L31: On a repository you know, you remember where things are. On one you don't (a new job, a dependency you have to debu
> L47: **For people.** The same index answers you directly. `eulix vizeulize` opens the call graph in your browser, search

## 星数曲线

```mermaid
xychart-beta
    title "Nurysso/eulix 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-02", "2026-12-17", "2026-12-19"]
    y-axis "stars" 21 --> 27
    line [22, 23, 25, 26, 26]
```

2026-11-20 22 → 2026-12-19 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8393dc15047` · [字段定义](../../DATASET.md)*
