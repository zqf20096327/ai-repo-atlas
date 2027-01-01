# ltspace/dowse

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ltspace/dowse) · [官网](https://lter.space/dowse/) · 个人维护 · 中文 README

**Windows 离线全文搜索工具：搜 PDF、Office、代码与截图内容并接入 AI agent**

约 15 MB 的 Windows 桌面应用，通过 Tantivy BM25 索引本地 PDF、Office 文档、78 种代码格式与图片 OCR 文本，Alt+` 唤起悬浮搜索并跳转 file:line；OCR 使用 Windows 系统内置能力，全程离线无遥测。内置 dowse mcp 服务器（stdio），向 Claude Desktop、Codex 等 agent 暴露 multi_search、recent_files 等只读工具，且默认排除 .env 与私钥文件。支持拼音、中日韩文与 GBK 编码检索，提供安装包、Cargo 安装与源码构建三种途径。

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

- 本地索引搜索 PDF/Office/代码/截图 OCR 文本，全程离线
- 内置 MCP 服务器，为 AI agent 提供只读检索工具
- 支持拼音/中日韩文/GBK 检索，跳转精确 file:line
- 秘密防火墙默认排除 .env、.ssh、私钥等敏感文件

## 适用场景

- 在大量 PDF 与扫描件中定位具体内容
- 在代码仓库中按符号或注释精确跳转到行
- 让 Claude/Codex 等 agent 复用本地索引检索文件
- 按拼音缩写快速找中文文档

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Search the text inside your PDFs, Office docs, code, and screenshots. A ~15 MB Windows app that works offline, for 
> L95: Left alone, an agent greps the disk file by file, or leans on a local vector stack that weighs a gigabyte. `dowse m
> L186: - **Two crates**: `dowse` (Tantivy BM25 + RRF core, `jieba`/pinyin, `chardetng`, extractors, Secret Firewall, WinR

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/dowse 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56]
```

2026-12-21 52 → 2027-01-01 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b098d0bad1bc` · [字段定义](../../DATASET.md)*
