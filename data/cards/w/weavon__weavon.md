# weavon/weavon

⭐ 1,454 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Pandoc 3.15 的单文件 Rust 替代品，内置 PDF 引擎**

以单个 11.33 MB Rust 二进制提供文档格式转换：原生模式读取 67 种格式、写出 86 种，兼容模式实现 Pandoc 3.15 命令行（52 输入/77 输出格式），通过全部 67,395 条存储的 Pandoc 一致性测试。内置 PDF 引擎无需安装 TeX，支持 Lua 5.4 过滤器、citeproc、WebAssembly 过滤器、文档检索/去密/邮件合并、Git 合并 Word、MCP/LSP 接口与 RAG 分块。提供 macOS/Linux/Windows 预构建程序、Homebrew/Scoop/crates.io/.deb/.rpm 包及容器镜像。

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

- 原生模式支持 67 种输入、86 种输出格式，兼容模式运行 Pandoc 3.15 命令行
- 内置 PDF 引擎，无需安装 TeX 即可生成 PDF
- 支持 PDF 签名、PDF/A-2u 与 PDF/UA-1 检查、提示注入检测
- 提供 MCP、LSP、RAG 分块与 Python/Node.js 绑定

## 适用场景

- 在 CI 或本地批量转换 Markdown/Word/HTML/LaTeX 文档
- 无需安装 TeX 的环境中生成 PDF
- 替换现有 Pandoc 命令（--as-pandoc 链接）
- 为文档语料生成 RAG 分块或检索索引

## 场景标签

 · 领域:文档处理/开发工具

## 证据(README 行号)

> L7:  Drop-in Pandoc 3.15 in one 11.33 MB Rust binary, with a built-in PDF engine that needs no TeX.
> L20: Weavon converts documents between formats such as Markdown, Word, HTML,
> L52: |Checks and search|`weavon lint`, `weavon diff`, and `weavon extract`|`weavon check --checks injection` finds hidde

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1eb9a9d02b86` · [字段定义](../../DATASET.md)*
