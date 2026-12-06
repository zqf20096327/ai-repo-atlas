# weavon/weavon

⭐ 608 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**面向写作者与开发者的 Pandoc 安全 Rust 替代品，可无损替换**

以单个 Rust 二进制提供 Pandoc 3.13 兼容的文档转换工具，自称通过 65,891/65,937 基线测试单元（99.93%）。以 `pandoc` 名称运行即进入兼容模式，沿用现有脚本与过滤器；功能覆盖 129 种格式转换、Lua 5.4 过滤器、citeproc、内置 PDF 引擎（免 TeX）、EPUB/DOCX/HTML 项目构建，另提供 RAG chunker（weavon extract）、语义 diff、lint、MCP/LSP 接口与 WebAssembly 模块。提供 VS Code/Neovim 插件及 Python/Node 绑定。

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

- 单二进制实现 Pandoc 3.13 兼容模式（--as-pandoc/setup --as-pandoc）
- 内置 Rust PDF 引擎，无 TeX 写 PDF 1.7
- weavon extract 提供 RAG 文本分块，weavon mcp/lsp 提供 MCP 与编辑器集成
- 沙箱 WebAssembly 过滤器与 Python/Node.js 绑定

## 适用场景

- 在现有 Pandoc/Quarto/R Markdown 流水线中原样替换转换命令
- 从 Markdown 项目一键构建 PDF/EPUB/DOCX/HTML 书籍
- 为 LLM RAG 流程提取文档文本分块
- 在 CI 中统一安装并做文档 lint 与格式化

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: Run it as `pandoc` to use your existing scripts and filters in Pandoc 3.13
> L39: - Extract text or chunks with `weavon extract`. Use `weavon redact` to remove
> L37: - Connect tools through the Model Context Protocol with `weavon mcp`.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b27d966b7f91` · [字段定义](../../DATASET.md)*
