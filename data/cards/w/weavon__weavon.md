# weavon/weavon

⭐ 1,384 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**为需要文档格式转换的用户提供的 Pandoc 3.14 单二进制替代品**

用 Rust 编写的单二进制文档转换与发布工具，读取 56 种格式、写出 83 种格式（原生模式），以 `pandoc` 命令或 `--compat=pandoc` 运行时镜像 Pandoc 3.14 行为（67,041 个基线测试全部通过）。原生模式提供无需 TeX 的内置 PDF 引擎、HTML 书籍、RAG 分块、语义 diff、Word redlines、遮盖、邮件合并、MCP/HTTP 服务器、Lua 5.4 与沙箱 WebAssembly 过滤器。安装覆盖 macOS/Linux/Windows 预编译包，源码构建需 Rust 1.88 与 C 编译器。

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

- 单二进制 10.19 MB，读取 56 种、写出 83 种格式
- 内置 PDF 引擎，PDF 输出不依赖 TeX 安装
- 提供 `weavon setup pandoc` 建立 pandoc 链接以替换原命令
- 支持 Lua 5.4、JSON 1.22 双向过滤器与沙箱 WebAssembly 过滤器

## 适用场景

- 将 Markdown 批量转换为 HTML、Word 与 PDF
- 在 CI 中以现有 Pandoc 命令无改动切换到 Weavon
- 为 RAG 流程对文档做分块处理
- 对 PDF 内容做读取、遮盖与合规校验

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 75 --> 1503
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384]
```

2026-12-05 194 → 2026-12-22 1,384（+1,190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6c57208e7c5d` · [字段定义](../../DATASET.md)*
