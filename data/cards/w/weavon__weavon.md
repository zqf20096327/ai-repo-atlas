# weavon/weavon

⭐ 608 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Pandoc 3.13 的 Rust 文档格式转换器替代品**

用 Rust 编写的文档转换程序，以 Pandoc 3.13 替代品形式提供，可在兼容模式下响应 `pandoc` 命令并复用既有脚本与过滤器，基线测试报告 65,891/65,937 单元通过。支持 Markdown、HTML、Word、LaTeX 等格式互转，内置 Lua 5.4 过滤器、CSL 引文处理、无需 TeX 的 PDF 引擎，并提供 `weavon mcp`（Model Context Protocol）、`weavon extract` 文本/chunk 抽取、semantic diff、lint、server 模式等原生功能。提供安装脚本、Homebrew/Scoop/Cargo、Docker 镜像及 Python/Node 绑定。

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

- 以 `pandoc` 名称运行进入 Pandoc 3.13 兼容模式，兼容率 99.93%（自报告）
- 内置 PDF 引擎 `--pdf-engine=embedded`，无需 TeX 安装
- 支持 Lua 5.4 过滤器、JSON 过滤器与 `--citeproc` CSL 引文
- `weavon mcp` 接入 Model Context Protocol，`weavon extract` 输出文本/chunk

## 适用场景

- 在既有 Pandoc/Quarto/Make 文档流水线中替换 Pandoc 命令
- 从 Markdown 项目构建 PDF、EPUB、DOCX、HTML 图书
- 为 RAG 流程抽取文档 chunk
- 在 VS Code/Neovim 中做文档转换、lint 与格式化

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L35: - Connect tools through the Model Context Protocol with `weavon mcp`.
> L169: Start Weavon with the name `pandoc` and it runs in compat mode, which behaves
> L285: Native mode starts when you run the program as `weavon`. It accepts the same

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 153 --> 649
    line [194, 608]
```

2026-12-05 194 → 2026-12-06 608（+414）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `851beadb0244` · [字段定义](../../DATASET.md)*
