# weavon/weavon

⭐ 1,384 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**安全 Rust 编写的 Pandoc 3.14 单二进制替代品**

单文件 Rust 文档转换与发布工具：读取 56 种格式、写出 83 种格式，以 `--compat=pandoc` 模式通过 Pandoc 3.14 全部一致性测试（67,041/67,041）。原生模式提供内置 PDF 引擎（无需 TeX）、Lua 5.4 与沙箱 WASM 过滤器、citeproc、RAG 分块、语义 diff、邮件合并、MCP/HTTP 服务与提示注入检查。安装途径覆盖安装脚本、brew/scoop/mise、deb/rpm、cargo 与容器镜像；源码构建需 Rust 1.88 与 C 编译器。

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

- 单二进制 10.19 MB，读取 56 种格式、写出 83 种格式
- 内置 PDF 引擎无需 TeX，含 PDF/A-2u 与 PDF/UA-1 检查
- Pandoc 3.14 一致性测试 100% 通过，可作 drop-in 替换（pandoc 链接）
- 提供 MCP/HTTP 服务、RAG 分块与文档提示注入检查

## 适用场景

- 在 CI 或本机替代 Pandoc 做文档格式批量转换
- 无 TeX 环境下从 Markdown 生成排版 PDF
- 为 RAG 流水线切分文档并检索本地文档库
- 编辑与脱敏 DOCX/PDF（批注、修订、redact）

## 场景标签

`文档解析` · 领域:知识与检索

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `0e2b5fabc148` · [字段定义](../../DATASET.md)*
