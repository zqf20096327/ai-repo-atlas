# weavon/weavon

⭐ 1,343 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**给文档转换用户的 Pandoc 单文件替代品，支持 56 入/83 出格式**

用 Rust 编写的单二进制文档转换与发布工具，可在兼容模式下作为 Pandoc 3.14 的替代运行（自述通过 67,041 项基准测试），原生模式提供内置 PDF 引擎（无需 TeX）、HTML 书籍、RAG 分块、语义 diff、Word 修订、邮件合并、MCP/HTTP 服务器、LSP 及 Lua/WASM 过滤器。安装途径覆盖安装脚本、Homebrew、Scoop、mise、deb/rpm、crates.io、GitHub Actions 与容器镜像；GNU Linux 预编译版要求 GLIBC 2.35+，另提供静态 musl 版本。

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

- 读取 56 种格式、写出 83 种格式（原生模式）
- 内置 PDF 引擎，无需安装 TeX
- 支持 Lua 5.4、JSON 与沙箱 WebAssembly 过滤器及 citeproc 引用处理
- 提供 RAG 分块、MCP/HTTP 服务器与 LSP

## 适用场景

- 在已有 Pandoc 工作流中原样替换 pandoc 命令
- Markdown/Word/LaTeX/PDF 等格式间批量转换与发布为 HTML 书籍
- 为 RAG 流水线生成分块
- 在 CI 或容器中转换文档并输出 PDF

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: into each other, and it works as a drop-in replacement for Pandoc 3.14 . In
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail
> L264: Weavon has two modes. The name of the program and the `--compat` option

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 80 --> 1457
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343]
```

2026-12-05 194 → 2026-12-18 1,343（+1,149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c7cf6da57b2b` · [字段定义](../../DATASET.md)*
