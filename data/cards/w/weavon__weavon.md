# weavon/weavon

⭐ 1,155 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**给文档转换用户替代 Pandoc 的单二进制 Rust 工具**

用 Rust 编写的单二进制文档转换与发布工具，自称 Pandoc 3.14 的 drop-in 替代品：native 模式读取 56 种格式、写入 83 种，兼容模式可镜像 Pandoc 3.14 行为（基线测试 66,997/67,022 通过）。内建无需 TeX 的 PDF 引擎、Lua 5.4 与沙箱 WebAssembly 过滤器、citeproc 引用处理，并提供 RAG chunking、语义 diff、lint、MCP/HTTP 服务器等 native 功能。面向需要批量转换与发布文档的开发者和写作者，支持 CLI、GitHub Actions、容器与多语言绑定。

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

- 单二进制 8.98 MB，读取 56 种格式、写入 83 种格式
- 内建 PDF 引擎，PDF 输出无需安装 TeX
- 提供 RAG chunking、语义 diff、lint、MCP 与 HTTP 服务器等 native 功能
- 以 `--as-pandoc` 链接后可作为 pandoc 命令直接运行

## 适用场景

- 在无 TeX 环境的 CI 中将 Markdown 批量转为 HTML/Word/PDF
- 把现有依赖 Pandoc 的构建管线切换为同一命令行接口
- 为 RAG 管线把文档切分为语块
- 将 Word、LaTeX、HTML 等格式互相转换发布

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L32: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L33: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 98 --> 1251
    line [194, 608, 774, 893, 975, 1095, 1155]
```

2026-12-05 194 → 2026-12-13 1,155（+961）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `c2f725d99279` · [字段定义](../../DATASET.md)*
