# weavon/weavon

⭐ 1,307 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**单二进制 Rust 文档转换器，可替代 Pandoc 并内置 PDF 引擎**

用 Rust 编写的单二进制文档转换与发布工具，读取 56 种、写入 83 种格式，作为 Pandoc 3.14 的替代运行（--compat=pandoc 或以 pandoc 名称启动）。原生模式额外提供无需 TeX 的内置 PDF 引擎、HTML 书籍、RAG 分块、语义 diff、Word 红线、遮盖、邮件合并、MCP/HTTP 服务器、Lua 5.4 与沙箱 WebAssembly 过滤器。提供安装脚本、brew/scoop/cargo/.deb/.rpm 及容器镜像等多种获取方式。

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

- 8.98 MB 单二进制，覆盖 56 输入 / 83 输出格式
- 内置 PDF 引擎，无需 TeX 安装
- 以 pandoc 名称运行时镜像 Pandoc 3.14 行为（67,041 项基线测试通过）
- 提供 RAG 分块、语义 diff、MCP/HTTP 服务器等原生功能

## 适用场景

- 在文档流水线中替换 Pandoc 命令而不改动现有脚本
- 不装 TeX 即可从 Markdown 生成 PDF
- 把 Word/HTML/LaTeX/PDF 等格式互转并批量发布书籍
- 为 RAG 流水线做文档分块预处理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L22: into each other, and it works as a drop-in replacement for Pandoc 3.14 . In
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 83 --> 1418
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307]
```

2026-12-05 194 → 2026-12-16 1,307（+1,113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `d3de699c4d4c` · [字段定义](../../DATASET.md)*
