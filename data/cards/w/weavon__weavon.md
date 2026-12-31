# weavon/weavon

⭐ 1,444 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**给文档转换用户的无 TeX 单二进制 Pandoc 替代品**

用 Rust 编写的文档格式转换程序，定位为 Pandoc 3.15 的 drop-in 替代：可通过 `pandoc` 链接或 `--compat=pandoc` 复用 Pandoc 命令行，自述通过全部 67,395 条存储的 Pandoc 兼容性测试。原生模式读取 67 种、写出 86 种格式，内置 PDF 引擎（无需安装 TeX），支持 Lua 5.4 过滤器、WebAssembly 过滤器、引用处理（citeproc）、diff、lint、文档搜索与索引。面向需要多格式文档转换与发布流程的开发者和写作者。以预编译二进制、包管理器、crates.io 与容器镜像分发。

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

- 单文件约 11.33 MB 二进制内置 PDF 引擎，无需 TeX
- 自述 100% 通过存储的 Pandoc 3.15 兼容性测试，支持 `pandoc` 链接 drop-in
- 原生读取 67 种格式、写出 86 种格式；支持 Lua 5.4 与 WebAssembly 过滤器
- 附带 MCP、LSP、文档索引/搜索（index/grep/read）与 RAG chunker 等附加功能

## 适用场景

- 把 Markdown 批量转换成 HTML、Word、PDF，无需维护 TeX 环境
- 在既有依赖 pandoc 命令的工作流中原位替换为 Weavon
- 通过 GitHub Actions 或容器镜像在 CI 中做文档构建
- 对文档文件夹做索引、搜索和按 token 限制读取片段

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7:  Drop-in Pandoc 3.15 in one 11.33 MB Rust binary, with a built-in PDF engine that needs no TeX.
> L23: and writes 86 . Run it as `pandoc` or pass `--compat=pandoc` to use
> L50: |Publishing and workflows|Batch build, watch, diff, chunk, MCP, LSP, HTML books|Persistent `.weavon-cache`, `weavon

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 24 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 69 --> 1569
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421, 1428, 1434, 1443, 1444]
```

2026-12-05 194 → 2026-12-31 1,444（+1,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9c8d8f61013d` · [字段定义](../../DATASET.md)*
