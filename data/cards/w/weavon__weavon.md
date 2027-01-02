# weavon/weavon

⭐ 1,450 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**以 Rust 实现的 Pandoc 替代品，提供 67 入/86 出格式转换与内置 PDF 引擎**

单一 Rust 二进制的文档格式转换工具，兼容 Pandoc 3.15 命令行（存储一致性测试 100% 通过），原生模式读取 67 种格式、写出 86 种；内置无需 TeX 的 PDF 引擎，支持 PDF 签名/合并/水印/表单、DOCX/XLSX/PPTX 编辑、邮件合并、Git 下 Word 合并、引文检查、文档内隐藏 AI 指令检测、diff/lint、文档搜索与 token 限制读取，并提供 Lua 5.4/WebAssembly 过滤器、MCP、LSP、RAG 分块与 WebAssembly 绑定。安装覆盖一键脚本、包管理器、GitHub Actions 与容器镜像。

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

- 单二进制兼容 Pandoc 3.15 命令行，67 输入/86 输出格式
- 内置 PDF 引擎无需安装 TeX
- PDF 编辑（旋转/签名/水印/表单/涂黑）与 Office 文件编辑、邮件合并
- MCP、LSP、RAG chunker、文档搜索与注入检测

## 适用场景

- 替代现有 Pandoc 工作流做 Markdown/Word/LaTeX/PDF 转换
- 不装 TeX 直接从 Markdown 生成 PDF
- 在 Git 流程中合并 Word 文件、批量构建与预览文档
- 为 RAG 管线对文档分块并检测文档中的隐藏注入指令

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7:  Drop-in Pandoc 3.15 in one 11.33 MB Rust binary, with a built-in PDF engine that needs no TeX.
> L20: Weavon converts documents between formats such as Markdown, Word, HTML,
> L50: |Publishing and workflows|Batch build, watch, diff, chunk, MCP, LSP, HTML books|Persistent `.weavon-cache`, `weavon

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 26 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 1575
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421, 1428, 1434, 1443, 1444, 1450, 1450]
```

2026-12-05 194 → 2027-01-02 1,450（+1,256）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c0a39a2f97b7` · [字段定义](../../DATASET.md)*
