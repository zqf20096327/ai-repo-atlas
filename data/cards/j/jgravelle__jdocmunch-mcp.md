# jgravelle/jdocmunch-mcp

⭐ 209 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/jgravelle/jdocmunch-mcp) · [官网](https://j.gravelle.us/jDocMunch) · 个人维护

**面向编程 Agent 的 MCP 文档检索服务：按节取文档而非整文件**

jDocMunch 是一个 MCP 服务器，将文档集按标题层级解析为节树并记录字节偏移，Agent 可检索单个章节、标题子树或排序搜索结果，避免把整份文件读入上下文窗口。支持 Markdown、RST、AsciiDoc、Jupyter、HTML、OpenAPI 等格式，本地运行，通过 init 自动写入 MCP 客户端配置。发布流程带 nDCG 0.95 的检索质量回归门禁。个人使用免费，商业使用需付费许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按标题层级建节树索引，字节级精确抽取原始文件内容
- BM25 与语义余弦融合搜索，compact/fields/snippet_bytes 进一步压缩响应
- 支持 GitHub 仓库直连索引与超大文件夹的 CLI 索引路径（1 万文件上限）
- 可选 OCR 读取扫描版 PDF，仅使用本机已装的 Tesseract 或 Windows OCR

## 适用场景

- 让编程 Agent 只读取所需章节，降低文档上下文消耗
- 索引本地 docs 目录或 GitHub 仓库供 MCP 客户端查询
- 对扫描版 PDF 建立可搜索的文档索引
- 检查文档覆盖率、过期页面与断链等文档健康问题

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **jDocMunch is an MCP server for coding agents that retrieves the exact documentation section a task needs, without 
> L22: **The mechanism.** jDocMunch parses a documentation set into a section tree keyed by heading hierarchy, stores each
> L56: **Requirements:** Python 3.10+, any MCP-compatible client.

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jdocmunch-mcp 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-26", "2026-12-05", "2026-12-08"]
    y-axis "stars" 205 --> 210
    line [206, 207, 208, 209, 209]
```

2026-11-08 206 → 2026-12-08 209（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc9d0f174f99` · [字段定义](../../DATASET.md)*
