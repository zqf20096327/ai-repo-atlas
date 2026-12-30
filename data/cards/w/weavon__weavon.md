# weavon/weavon

⭐ 1,443 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**为文档转换用户提供 Pandoc 3.15 的单文件 Rust 替代实现**

用 Rust 编写的单二进制文档转换与发布工具，以 drop-in 方式替代 Pandoc 3.15：通过 conformance 测试 67,395/67,395，可经 `pandoc` 链接或 `--compat=pandoc` 进入兼容模式；以 `weavon` 名义运行时启用内置 PDF 引擎（无需 TeX）、RAG 分块、语义 diff、文档 lint、MCP/HTTP 服务器、Lua 5.4 与沙箱 WASM 过滤器等原生功能。原生模式读取 67 种、写出 86 种格式。提供 install.sh、brew、scoop、deb/rpm、cargo、Docker 镜像等多种安装途径；GNU 版本要求 GLIBC_2.35。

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

- 单文件 11.33 MB 二进制，替代 Pandoc 3.15 并通过其全部一致性测试
- 读取 67 种、写出 86 种格式，内置无需 TeX 的 PDF 引擎
- RAG 分块、语义 diff、文档 lint、MCP/HTTP 服务器等原生模式功能
- 支持 Lua 5.4 过滤器与沙箱 WebAssembly 过滤器

## 适用场景

- 替代现有 Pandoc 工作流，转换 Markdown/Word/HTML/LaTeX/PDF
- 不安装 TeX 的环境下生成 PDF
- 为 RAG 管道对文档做分块
- 在 CI 中以容器方式批量转换文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail
> L32: filters, and sandboxed WebAssembly filters. Weavon is an independent project

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 23 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 70 --> 1567
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421, 1428, 1434, 1443]
```

2026-12-05 194 → 2026-12-30 1,443（+1,249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a3216b7bfec9` · [字段定义](../../DATASET.md)*
