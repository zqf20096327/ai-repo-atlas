# caelum29/calibre-mcp

⭐ 35 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/caelum29/calibre-mcp) · [官网](https://www.npmjs.com/package/calibre-mcp) · 个人维护

**连接 Claude 等 MCP 客户端与 Calibre 书库的 MCP 服务器**

Node 实现的 MCP 服务器，通过 Calibre Content Server 接入电子书库：提供 20 个工具覆盖搜索、读取、目录浏览、元数据审计与恢复（Open Library/Google Books）、去重合并等；写操作默认关闭，需双重开关且预览确认后生效。语义搜索为可选项，基于 @huggingface/transformers 的 multilingual-e5-small 嵌入与交叉编码器重排，支持混合检索与跨语言查询（英/俄/乌克兰语）。默认只读、经 Content Server 写入以避免与 Calibre GUI 冲突。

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

- 20 个工具：搜索、读取、元数据审计恢复、去重合并、批量编辑
- 语义搜索为可选项：hybrid 向量+关键词检索，RRF 融合与交叉编码器重排
- 写入默认关闭，预览优先、需确认，全部经 Content Server 路由
- Claude Desktop 内渲染 3D 封面流、书籍卡片与图片查看器（MCP Apps）

## 适用场景

- 用自然语言在整个书库或单本书内做语义检索并定位段落
- 清理书库：查重合并、审计元数据质量、从原始文件名恢复真实元数据
- 在 Claude Desktop 中浏览书库并与 AI 对话式管理藏书

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: > **A Calibre MCP server** — connect Claude (or any MCP client) to your
> L25: - ** 20 tools** for searching, reading, curating and (opt-in) editing a library: search,
> L47: - **Calibre** with the **Content Server running** (in Calibre: *Connect/share → Start

## 星数曲线

```mermaid
xychart-beta
    title "caelum29/calibre-mcp 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-04", "2026-12-09"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-10 27 → 2026-12-09 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `9552fe58f904` · [字段定义](../../DATASET.md)*
