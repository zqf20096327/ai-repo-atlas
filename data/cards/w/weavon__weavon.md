# weavon/weavon

⭐ 975 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Rust 单二进制文档转换器，替代 Pandoc 并内置 PDF 引擎**

用 Rust 编写的单二进制文档转换与发布工具：读取 56 种、输出 83 种格式，兼容 Pandoc 3.14 命令行（v0.3.0 基线测试 99.96% 通过，0 回归）。以 `weavon` 运行解锁原生功能：无需 TeX 的内置 PDF 引擎、HTML 书籍、RAG 分块、语义 diff、Word redlines、MCP/HTTP 服务器、Lua 5.4 与沙箱 WASM 过滤器。安装途径覆盖 macOS/Linux/Windows 安装脚本、Homebrew、Scoop、crates.io、GHCR 容器镜像，并可作为 Rust 库使用；另有 `--as-pandoc` 模式让既有 Pandoc 脚本直接运行。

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

- 单一 8.98 MB 二进制实现 Pandoc 3.14 兼容（基线 99.96% 通过）
- 内置 PDF 引擎无需 TeX，支持 PDF/A-2u 与 PDF/UA-1 检查
- 读取 56 种格式、输出 83 种格式，支持 Lua 5.4 与 WASM 过滤器
- 提供 RAG chunker、MCP/HTTP 服务器与 LSP

## 适用场景

- 把现有 Pandoc 文档转换脚本无改动切换到 Rust 实现
- 无 TeX 环境下从 Markdown 生成 PDF 与电子书
- 为 RAG 流水线做文档分块预处理
- 在 CI 中通过 GitHub Actions step 替换 Pandoc 步骤

## 场景标签

 · 领域:文档处理/出版工具

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L32: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L33: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 116 --> 1053
    line [194, 608, 774, 893, 975, 975]
```

2026-12-05 194 → 2026-12-11 975（+781）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `8717e90c2cca` · [字段定义](../../DATASET.md)*
