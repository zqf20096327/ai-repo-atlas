# weavon/weavon

⭐ 1,421 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**Pandoc 3.14 的 Rust 单二进制替代，支持56入83出格式转换**

单个 11.36 MB Rust 二进制的文档转换与发布工具，读取 56 种格式、写入 83 种（兼容模式下 52/77）。以 `--compat=pandoc` 或 `pandoc` 链接方式镜像 Pandoc 3.14 行为（自称通过全部 67,143 项一致性测试）；以 `weavon` 名称运行时解锁原生功能：无 TeX 依赖的内置 PDF 引擎、HTML books、RAG 分块、语义 diff、Word 批注、脱敏、邮件合并、MCP/HTTP 服务器、Lua 5.4 与沙箱 WebAssembly 过滤器。提供安装脚本、brew/scoop/mise、deb/rpm、crates.io 及 ghcr 容器镜像等多种分发方式。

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

- 单二进制支持 56 输入/83 输出格式转换
- 内置 PDF 引擎，无需安装 TeX 即可输出 PDF
- 可用 pandoc 命令名以 Pandoc 3.14 兼容模式运行
- 提供 MCP 服务器、RAG 分块、注入检查等面向 LLM 工作流的功能

## 适用场景

- 在无 TeX 环境的容器里把 Markdown 转 PDF
- 替换现有 Pandoc 工作流而保持命令参数不变
- 为 RAG 流水线做文档分块与索引
- 对 DOCX/PPTX/XLSX 做模板填充与批量编辑

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 20 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 72 --> 1543
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421]
```

2026-12-05 194 → 2026-12-26 1,421（+1,227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `7f668947cf8b` · [字段定义](../../DATASET.md)*
