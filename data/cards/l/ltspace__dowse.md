# ltspace/dowse

⭐ 56 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ltspace/dowse) · [官网](https://lter.space/dowse/) · 个人维护 · 中文 README

**Windows 离线全文搜索工具：搜文档/代码/截图内容并供 AI agent 查询**

约 15 MB 的 Windows 桌面应用，对 PDF、Office 文档、代码文件与截图建立本地索引，支持按内容搜索、OCR 识别扫描件与图片文字（最多 25 页扫描 PDF）、拼音/中文/日韩文匹配，Alt+` 呼出悬浮框并跳转到编辑器具体行。内置 MCP 服务器（stdio）以只读方式向 AI agent 提供搜索工具与内置 prompt，索引与密钥文件留在本机。安装包未代码签名，提供 Cargo 安装与源码构建途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线索引：BM25（Tantivy）+ RRF 并行同义词搜索，支持 query 语法与拼音匹配
- Windows 内置 OCR 识别截图与扫描 PDF，图片与文字留在本地磁盘
- 内置 MCP 服务器：multi_search/recent_files/preview/read_file_chunk 等只读工具与 3 个内置 prompt
- Secret Firewall：.env、私钥等文件不入索引，read_file_chunk 仅读已索引快照

## 适用场景

- 在电脑里秒搜 PDF、Office 文档、代码与截图中的文字内容
- 让 Claude/Codex 等 AI agent 通过 MCP 查询本地文件索引
- 中文环境下按拼音或中文关键词检索文件内容

## 场景标签

 · 领域:效率工具/桌面搜索

## 证据(README 行号)

> L7:  Search the text inside your PDFs, Office docs, code, and screenshots. A ~15 MB Windows app that works offline, for 
> L35: ### Connect your AI agent (`dowse mcp`)
> L95: Left alone, an agent greps the disk file by file, or leans on a local vector stack that weighs a gigabyte. `dowse m

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/dowse 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-12-21 52 → 2027-01-02 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `aaea6c7e92d6` · [字段定义](../../DATASET.md)*
