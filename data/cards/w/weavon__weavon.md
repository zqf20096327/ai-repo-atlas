# weavon/weavon

⭐ 1,444 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**单二进制的 Pandoc 3.15 替代品：67 入 86 出格式文档转换**

Rust 编写的单二进制文档转换与发布工具，以 Pandoc 3.15 兼容模式运行（README 称通过全部 67,395 项一致性测试），可用 pandoc 命令名作为 drop-in 替代；以 weavon 运行时解锁原生功能：内置免 TeX 的 PDF 引擎、RAG 分块、语义 diff、Word 修订、MCP/HTTP 服务、Lua 5.4 与沙箱 WebAssembly 过滤器、文档中隐藏指令检查等。通过安装脚本、Homebrew、Scoop、mise、deb/rpm、cargo、容器镜像与 GitHub Actions 分发。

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

- 单二进制 11.33 MB，读取 67 种格式、输出 86 种
- 内置 PDF 引擎，PDF 输出无需安装 TeX
- 提供 RAG chunker、MCP 服务器、文档内 AI 提示注入检查
- 支持 Lua 5.4、双向 1.22 JSON 过滤器与沙箱 WASM 过滤器

## 适用场景

- 在原有 Pandoc/Quarto 工作流中无缝替换转换器
- Markdown/Word/LaTeX/PDF 互转并直接生成 PDF/A
- 为 RAG 流水线将文档切分为块并按 token 限制检索文档
- 检查收到的文档中是否含有针对 AI 模型的隐藏指令

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Weavon is a fast, single-binary document converter and publishing tool written
> L29: as `weavon` to unlock native features like a built-in PDF engine with no TeX,
> L30: HTML books, RAG chunking, semantic diff and Word redlines, redaction, mail

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 24 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 69 --> 1569
    line [194, 608, 774, 893, 975, 1095, 1155, 1214, 1271, 1307, 1324, 1343, 1360, 1368, 1378, 1384, 1392, 1406, 1416, 1421, 1428, 1434, 1443, 1444]
```

2026-12-05 194 → 2026-12-31 1,444（+1,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bd2f2b05124e` · [字段定义](../../DATASET.md)*
