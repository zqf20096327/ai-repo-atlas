# COPA-DATA/zenon-onlinehelp-mcp

⭐ 3 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/COPA-DATA/zenon-onlinehelp-mcp) · 组织维护

**向 LLM 工具开放 zenon 文档的 MCP server**

COPA-DATA 发布的开源 MCP server，将 onlinehelp.copadata.com 与 docs.copatools.com 的 zenon 文档暴露给 LLM 工具，提供 zenon_docs_search（返回标题/面包屑/摘要/URL，最多 10 条）与 zenon_docs_fetch（返回 markdown 全文）两个工具。默认数据源通过 Playwright 驱动无头 Chromium 实时驱动站点搜索框获取内容，也可切换到 copatools 公共 REST API。支持 stdio 与 Streamable HTTP 两种运行模式，可 Docker 化并通过 azd 部署到 Azure Container Apps。无内置认证，仅限 localhost 或置于网络控制之后；文档内容本身不受 MIT 许可覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search 与 fetch 两个 MCP 工具，返回带引用 URL 的文档检索与全文 markdown
- DOC_SOURCE 可切换 zenon（无头浏览器实时获取）与 copatools（公共 REST API）两个数据源
- 支持 stdio、Streamable HTTP 与 Docker 三种运行方式，azd 可部署至 Azure Container Apps + Front Door
- 产品版本、语言、产品模块（主手册/COM API/Add-In API）均可作检索参数

## 适用场景

- 在 Claude Code 等客户端中直接检索 zenon 官方文档并引用出处
- 为使用 zenon SCADA 的工程团队搭建共享的文档问答后端
- 排查 zenon 报警、API 调用等具体功能时获取原文段落

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: An MCP server that exposes the official zenon user documentation
> L6: a `search` tool for grounded, cited hits and a `fetch` tool for pulling a
> L75: The server speaks MCP over stdio. Add it to your MCP client's config,

## 星数曲线

```mermaid
xychart-beta
    title "COPA-DATA/zenon-onlinehelp-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fdbb163872b9` · [字段定义](../../DATASET.md)*
