# weavon/weavon

⭐ 1,406 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Pandoc 3.14 的 Rust 单文件替代品：56 输入/83 输出格式文档转换**

用 Rust 编写的单二进制文档转换与发布工具，兼容 Pandoc 3.14（宣称 67,041 个一致性测试全部通过），读取 56 种格式、写出 83 种。原生模式提供无需 TeX 的内置 PDF 引擎、HTML 书籍、RAG 分块、语义 diff、Word 修订、脱敏、邮件合并、MCP/HTTP 服务器，以及 Lua 5.4 与沙箱 WebAssembly 过滤器；`--compat=pandoc` 或以 `pandoc` 名称运行时镜像 Pandoc 行为。提供 macOS/Linux/Windows 预编译包、容器镜像、crates.io 源码安装及 GitHub Actions 集成。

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

- 单文件 11.36 MB 二进制，宣称通过 Pandoc 3.14 全部 67,041 项一致性测试
- 内置 PDF 引擎无需 TeX 安装，支持 PDF/A-2u 与 PDF/UA-1 检查
- 56 种输入格式与 83 种输出格式互转，含 DOCX/XLSX/PPTX 编辑与 PDF 编辑
- RAG 分块、MCP 与 HTTP 服务器、Lua 5.4 与沙箱 WASM 过滤器

## 适用场景

- 在 CI 中把 Markdown 批量转换为 HTML、Word、PDF
- 需要不依赖 TeX 的 Pandoc 兼容转换方案
- 为 RAG 流水线把文档切分成语料块
- 对文档做脱敏与提示注入检查

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `49bc28e84e0d` · [字段定义](../../DATASET.md)*
