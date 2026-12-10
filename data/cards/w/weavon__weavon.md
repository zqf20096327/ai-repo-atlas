# weavon/weavon

⭐ 975 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**单二进制文档转换器，可替代 Pandoc 并内置 PDF 引擎**

用 Rust 编写的文档转换与发布工具，读取 56 种格式、输出 83 种（原生模式），可作 Pandoc 3.14 的 drop-in 替代（基准测试 66,119 个单元通过 99.93%）。以约 9 MB 单二进制发布，内置无需 TeX 的 PDF 引擎，支持 Lua 5.4 过滤器、citeproc、沙箱 WebAssembly 过滤器。原生模式额外提供 RAG 分块、语义 diff、MCP/HTTP 服务器、lint、mail merge 等。提供 CLI 安装脚本、Homebrew/Scoop/Cargo、Docker 镜像与 GitHub Actions。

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

- 单 9.00 MB 二进制实现 56 输入/83 输出格式转换
- 内置 PDF 引擎，PDF 输出无需 TeX 安装
- 支持 Lua 5.4、JSON 与沙箱 WebAssembly 过滤器
- 原生模式提供 RAG 分块、语义 diff、MCP 与 HTTP 服务器

## 适用场景

- 把 Markdown 批量转换为 HTML、Word 与 PDF
- 在现有 Pandoc 工作流中以 drop-in 方式替换二进制
- 为 RAG 流水线生成文档分块
- 在 CI 中通过 GitHub Actions 集成文档构建

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L32: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L33: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 116 --> 1053
    line [194, 608, 774, 893, 975]
```

2026-12-05 194 → 2026-12-10 975（+781）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `1bdfa70f01f7` · [字段定义](../../DATASET.md)*
