# weavon/weavon

⭐ 1,324 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**给写作者与开发者的 Pandoc 替代文档转换器，含 RAG 分块**

用 Rust 编写的单文件文档转换与发布工具，以 drop-in 方式替代 Pandoc 3.14：原生模式读取 56 种、写入 83 种格式；兼容模式下通过 67,041 项 Pandoc 基线测试。原生功能包括无需 TeX 的内置 PDF 引擎、HTML 书籍、面向 RAG 的分块、语义 diff 与 Word 修订、MCP 与 HTTP 服务、Lua 5.4 与沙箱 WebAssembly 过滤器。提供 macOS/Linux/Windows 安装脚本、Homebrew/Scoop/mise、deb/rpm、crates.io 与容器镜像。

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

- 单二进制替代 Pandoc 3.14，兼容模式通过 67,041 项基线测试
- 内置 PDF 引擎，无需安装 TeX
- 支持 56 种输入/83 种输出格式，Lua 5.4 与 WebAssembly 过滤器
- 提供 RAG 分块、语义 diff、MCP/HTTP 服务等原生功能

## 适用场景

- 在现有 Pandoc/Quarto 工作流中直接替换为单二进制转换器
- Markdown 转 HTML/Word/PDF 而不依赖 TeX 环境
- 为 LLM 检索流程对文档做 RAG 分块
- CI 中通过 GitHub Actions 或容器镜像批量转换文档

## 场景标签

 · 领域:文档处理/发布工具链

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 81 --> 1437
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324]
```

2026-12-05 194 → 2026-12-17 1,324（+1,130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e000e6afb1bb` · [字段定义](../../DATASET.md)*
