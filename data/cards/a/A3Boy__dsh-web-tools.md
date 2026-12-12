# A3Boy/dsh-web-tools

⭐ 49 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/A3Boy/dsh-web-tools) · 个人维护 · 中文 README

**给 DSH 与 MCP 客户端提供多源网页搜索与抓取**

面向 DeepSeek Harness（DSH）与 MCP 客户端的网页搜索与页面读取工具集，提供 web_search、web_fetch、web_read 三个模型工具。内置 10 个搜索服务商并支持自定义 JSON 端点，实现多密钥轮换、失败冷却与自动降级；web_read 用本地 BM25 在字符预算内排序返回相关段落与章节大纲，不调用额外 LLM。既可作为 DSH 原生插件安装，也可作为 stdio MCP 服务器独立运行；支持本地小红书与 X 会话检索，并附带账号风控警告。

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

- 10 个内置搜索服务商 + 自定义 REST JSON 端点与一键预设
- 多密钥轮换、失败冷却与自动 failover，三种并发路由模式（Single/Hedged/Fused）
- web_read 本地 BM25 段落排序，按字符预算控制上下文消耗，无需额外 LLM 调用
- 通过 CDP 复用本地 Chrome/Edge 读取小红书笔记与 X 会话线程

## 适用场景

- 让 AI agent 搜索网页时在多个来源间自动切换与降级
- 在 MCP 客户端（Cursor/Claude Code 等）中接入网页搜索工具
- 用 web_read 控制长文档页面的 token 消耗
- 检索小红书笔记评论与 X 推文回复树

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Reliable multi-provider web search and page reading for DeepSeek Harness (DSH) and MCP clients**
> L38: - **Works inside DSH or standalone via MCP**: Ships both as a native DSH Web plugin and as a standard stdio MCP ser

## 星数曲线

```mermaid
xychart-beta
    title "A3Boy/dsh-web-tools 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 40 --> 50
    line [41, 43, 44, 45, 46, 47, 49, 49]
```

2026-11-13 41 → 2026-12-12 49（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7c1f2852e488` · [字段定义](../../DATASET.md)*
