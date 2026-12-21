# Debiddo0506/paper-library-kit

⭐ 4 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Debiddo0506/paper-library-kit) · [官网](https://debiddo0506.github.io/paper-library-kit/) · 个人维护 · 中文 README

**为 AI 编码代理提供的文献知识图谱与防幻觉论文库工具包**

以 Git 为载体、面向 Claude Code/Codex/Cursor 等 AI 代理的文献管理工具包，提供 5 阶段流水线：Crossref/OpenAlex 文献检索与 DOI 防幻觉校验、PDF 转 Markdown（含 OCR）、逐字 «quote» 匹配与数字-单位邻接校验、4 源引文审计与零后端交互式演化时间线 HTML、多信号检索。通过 pip 安装 CLI，亦可作为本地 MCP Server 暴露 search/show/neighbors/path 四个只读工具，附带提示词模板与 Cursor/Windsurf/Codex 规则适配器。扫描版 PDF 的 OCR 依赖可选系统包 poppler-utils 与 tesseract-ocr。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plk verify 对 Markdown 中每个 DOI 实时比对 Crossref 标题相似度
- 逐字 «quote» 子串匹配与数字-单位邻接校验拦截编造引用
- PDF 转 === p.N === 两栏 Markdown + 裁剪插图，原始 PDF 本地归档不入 Git
- 本地 MCP Server 提供四个只读工具，已收录于官方 MCP Registry 与 Glama

## 适用场景

- 让 AI 代理做文献综述时校验 DOI 与引用是否真实存在
- 把 arXiv 论文批量转成 AI 可读的 Markdown 并裁剪插图
- 为研究课题构建可交互的论文技术演化图谱
- 调试时自动浮现相关论文与演化链路的 hook 提示

## 场景标签

`知识图谱` `科研工具` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: `paper-library-kit` is a **Git-native, verbatim-verified literature knowledge graph, PDF-to-Markdown pipeline, and 
> L101: ## Local MCP Server
> L113: Clients that support `mcpServers` (Claude Desktop, Claude Code, Cursor, etc.) can configure it directly:

## 星数曲线

```mermaid
xychart-beta
    title "Debiddo0506/paper-library-kit 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `26d06cb551ad` · [字段定义](../../DATASET.md)*
