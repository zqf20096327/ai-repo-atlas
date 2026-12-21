# lanz/tenable-docs-mcp

⭐ 3 · Go · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/lanz/tenable-docs-mcp) · [官网](https://github.com/lanz/tenable-docs-mcp/releases/latest) · 个人维护

**为 MCP 客户端查询 Tenable 产品文档的本地服务器，带引用链接**

以单文件 Go 二进制运行的 MCP 服务器，通过 stdio 与 Claude Desktop、VS Code、Cursor 等 MCP 客户端连接，回答 Tenable 产品文档的问题并给出章节级引用链接。本地内嵌 SQLite 索引覆盖 docs.tenable.com 及七个翻译站共约 21,200 页，索引每日自动更新；提供语言感知全文检索（FTS5 分词器）、版本与语言回退、引用链接校验（verify_citations）与文档空白上报机制。预置索引下载约 12 MB，本地约 380 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 多语言分词全文检索，覆盖八站点约 21,200 页
- 章节级稳定引用链接，发送前逐一校验（verify_citations）
- 单静态二进制（纯 Go，CGO_ENABLED=0），支持 amd64/arm64 三平台
- 索引每日自动更新，索引不可达时可回读线上站点

## 适用场景

- 在 Claude Desktop 中查询 Tenable 产品的设置默认值、端口要求、所需角色
- 让助手按产品版本和语言定位文档章节并附引用链接
- 校验回答草稿中的文档链接是否有效

## 场景标签

`文档问答` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L14: A Model Context Protocol server that answers questions from Tenable's product documentation, with a link to the exa
> L24: Tenable Docs MCP indexes that structure and exposes it through MCP tools, so an assistant can:
> L153: The server speaks MCP over stdio, so a client runs it as a command. **Connecting MCP clients** has a guide for eac

## 星数曲线

```mermaid
xychart-beta
    title "lanz/tenable-docs-mcp 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d79ef970ceae` · [字段定义](../../DATASET.md)*
