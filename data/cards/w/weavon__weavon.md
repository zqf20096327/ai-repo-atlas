# weavon/weavon

⭐ 1,406 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**面向文档转换需求的 Pandoc 3.14 单二进制替代品**

Rust 编写的单二进制文档转换与发布工具：读取 56 种格式、写出 83 种（Markdown/Word/HTML/LaTeX/PDF 等互转），以 `--compat=pandoc` 模式匹配 Pandoc 3.14 全部 67,041 个一致性测试单元。原生模式额外提供内置 PDF 引擎（无需 TeX）、RAG 分块、语义 diff、文档 lint、邮件合并、MCP/HTTP 服务器、Lua 5.4 与 WebAssembly 沙箱过滤器等。提供 shell 安装脚本、Homebrew/Scoop/mise、deb/rpm、cargo 与容器镜像等多种分发方式；以 pandoc 名义运行时 PDF 路径仍需 TeX。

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

- 单二进制 11.36 MB，56 输入/83 输出格式互转
- 内置 PDF 引擎，无需安装 TeX（原生模式）
- RAG 分块、语义 diff、提示注入检查等原生功能
- MCP 与 HTTP 服务器，Lua 5.4 与沙箱 WASM 过滤器

## 适用场景

- 把 Markdown 批量转成 HTML、Word 和 PDF 用于发布
- CI 中替换现有 Pandoc/Quarto 构建步骤（GitHub Actions 一行接入）
- 为 RAG 流程对文档做分块与索引
- 在不装 TeX 的容器里生成 PDF

## 场景标签

 · 领域:文档工具/内容发布

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 18 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 73 --> 1527
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406]
```

2026-12-05 194 → 2026-12-24 1,406（+1,212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `0d34773981cf` · [字段定义](../../DATASET.md)*
