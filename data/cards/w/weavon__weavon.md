# weavon/weavon

⭐ 1,360 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Pandoc 3.14 的单二进制替代品：56 输入/83 输出格式文档转换器**

用 Rust 编写的单二进制文档转换与发布工具，读取 56 种格式、写出 83 种格式，可按 Pandoc 3.14 兼容模式运行（67,041 项一致性测试全部通过）。原生模式提供无需 TeX 的内置 PDF 引擎、HTML 书籍、RAG 分块、语义 diff、Word redlines、邮件合并、MCP 与 HTTP 服务器、Lua 5.4 与沙箱 WASM 过滤器等。提供 macOS/Linux/Windows 预编译二进制、Homebrew/Scoop/mise/.deb/.rpm、cargo 安装、GitHub Actions 与 GHCR 容器镜像；源码构建需 Rust 1.88 与 C 编译器。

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

- 单二进制 10.19 MB，无需 TeX 的内置 PDF 引擎
- 以 `pandoc` 名义或 `--compat=pandoc` 作为 Pandoc 3.14 替代运行
- 原生功能：RAG 分块、语义 diff、Word redlines、MCP/HTTP 服务器、Lua 5.4 与沙箱 WASM 过滤器
- 多渠道分发：安装脚本、Homebrew、Scoop、mise、deb/rpm、cargo、GitHub Actions、GHCR 容器

## 适用场景

- 在现有 Pandoc/Quarto 工作流中原位替换文档转换步骤
- Markdown/Word/HTML/LaTeX/PDF 等格式互转并直接产出 PDF
- 为 LLM 管道把文档切分成 RAG 分块
- CI 中通过容器镜像或 GitHub Action 批量构建文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 78 --> 1476
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360]
```

2026-12-05 194 → 2026-12-19 1,360（+1,166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `bc93e46cbb5e` · [字段定义](../../DATASET.md)*
