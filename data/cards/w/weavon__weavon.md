# weavon/weavon

⭐ 1,428 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**面向文档转换用户的 Pandoc 替代品，Rust 单二进制实现**

以 Rust 编写的单二进制文档转换与发布工具，作为 Pandoc 3.15 的 drop-in 替代品运行：声称通过全部 67,395 项 Pandoc 一致性测试，提供 56 种输入与 83 种输出格式（原生模式 67/86），内置无需 TeX 的 PDF 引擎。原生模式额外提供 Lua 5.4 过滤器、RAG 分块、语义 diff、引用处理、MCP/HTTP 服务器、沙箱化 WebAssembly 过滤器等，并提供文档注入检查（weavon check --checks injection）。预编译二进制约 11.36 MB，支持多平台目标与 SHA-256 校验。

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

- 单一 11.36 MB Rust 二进制，可作 pandoc 命令直接运行
- 56 输入/83 输出格式转换，内置无需 TeX 的 PDF 引擎
- RAG 分块、语义 diff、MCP 与 HTTP 服务器等原生功能
- MIT 或 Apache-2.0 双许可

## 适用场景

- 在脚本与 CI 中用同一命令替换 Pandoc 转换 Markdown/Word/HTML/LaTeX
- 无需安装 TeX 即可将 Markdown 生成 PDF
- 将文档切分为 RAG 用的文本块
- 扫描文档中面向 AI 模型的隐藏指令

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 21 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 71 --> 1551
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421, 1428]
```

2026-12-05 194 → 2026-12-27 1,428（+1,234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ce12ff74930b` · [字段定义](../../DATASET.md)*
