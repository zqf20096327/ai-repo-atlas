# pallaprolus/mendeley-mcp

⭐ 59 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/pallaprolus/mendeley-mcp) · 个人维护

**让 Claude 等 MCP 客户端搜索管理 Mendeley 文献库的服务器**

一个连接 Mendeley 参考文献管理器与 LLM 应用的 MCP 服务器，提供 20 个工具：检索个人文献库与 Mendeley 全球目录、按 DOI 查找、管理文件夹与文档条目、读取 PDF 标注、写笔记、导出 BibTeX、下载附件及服务端提取 PDF 全文供模型阅读。支持 Claude Desktop、Cursor 等 MCP 兼容客户端。需注册 Mendeley API 应用获取 Client ID/Secret，通过 OAuth 授权向导认证，凭据存入系统 keyring。提供 pip、uv、Docker 与源码四种安装方式；仅支持含文本层的 PDF，扫描件需 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 MCP 工具：检索、DOI 查找、文件夹与文档增删改、BibTeX 导出
- 服务端提取 PDF 全文（上限 20 万字符），支持页码定位的短语检索
- OAuth 授权向导，凭据保存于系统 keyring
- 暴露最近文档与文件夹结构两个 MCP 资源

## 适用场景

- 在 Claude Desktop 中对话式检索和管理自己的 Mendeley 文献库
- 文献综述时让模型读取论文全文并总结
- 批量导出某文件夹的 BibTeX 引用条目
- 通过 DOI 向文献库添加新条目并整理标签

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: An MCP (Model Context Protocol) server that connects your Mendeley reference library to LLM applications like Claude
> L130: |Tool|Description|
> L41: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "pallaprolus/mendeley-mcp 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 49 --> 60
    line [50, 51, 53, 54, 55, 56, 57, 59, 59]
```

2026-11-20 50 → 2026-12-19 59（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d52bea6573f2` · [字段定义](../../DATASET.md)*
