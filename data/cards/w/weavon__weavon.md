# weavon/weavon

⭐ 1,416 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Rust 编写的 Pandoc 3.14 单二进制替代文档转换器**

用 Rust 实现的文档转换与发布工具，以单个 11.36 MB 二进制提供，兼容模式声称通过 Pandoc 3.14 全部 67,143 项基线测试，可通过 pandoc 命令名或 --compat 参数以 Pandoc 模式运行。原生模式读取 56 种格式、写出 83 种，内置无需 TeX 的 PDF 引擎，另提供 RAG 分块、语义 diff、文档 lint、提示注入检查、MCP/HTTP 服务、Lua 5.4 与沙箱 WebAssembly 过滤器。安装覆盖 macOS/Linux/Windows 预构建包、Homebrew/Scoop/cargo/.deb/.rpm 与容器镜像。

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

- 单二进制兼容 Pandoc 3.14，可通过 pandoc 命令直接替换运行
- 内置 PDF 引擎无需 TeX，支持 PDF/A-2u 与 PDF/UA-1 检查
- 56 输入/83 输出格式，含 RAG 分块与语义 diff、Word redlines
- 支持 Lua 5.4、JSON 1.22 与沙箱 WebAssembly 过滤器，提供 MCP 与 HTTP 服务

## 适用场景

- 批量将 Markdown 转换为 HTML、Word、PDF 而无需安装 TeX
- 替换现有 Pandoc 流水线（Quarto/Make/GitHub Actions）
- 为 RAG 流水线对文档做分块
- 对 DOCX/PDF 做编辑、脱敏与提示注入检查

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L32: filters, and sandboxed WebAssembly filters. Weavon is an independent project

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 19 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 72 --> 1538
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416]
```

2026-12-05 194 → 2026-12-25 1,416（+1,222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `477a8beed8e8` · [字段定义](../../DATASET.md)*
