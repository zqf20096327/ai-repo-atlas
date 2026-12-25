# virgiliojr94/book-to-skill

⭐ 40,846 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/virgiliojr94/book-to-skill) · 个人维护

**把书籍文档转成结构化 agent skill 的转换器，供 AI agent 按需加载**

一个 Python 转换工具：将技术书籍、文档文件夹或来源集合编译为符合 Agent Skills 标准（SKILL.md）的结构化技能，含逐章文件、术语表、模式与速查表，写到跨 agent 技能目录供 Copilot CLI、Claude Code 等宿主按需加载。分两个环节：确定性 Python 抽取器（PDF/EPUB/DOCX→文本）与由宿主 agent 执行的规格驱动生成器。搜索模式经 MCP 提供方（如 libgen-mcp）按题名/ISBN/DOI 逐章转换。声明不含任何书籍内容，需用户自备文件；扫描版 PDF 需自行 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 6.3 天,年发版 5,49 位贡献者
- 涨星:近 1 天 **+125**(自 20261016 起算)
- 安装:pypi 包 `pypdf` 月下载 125,991,621

## 能力要点

- 输出 SKILL.md + 逐章文件 + glossary/patterns/cheatsheet 的标准技能结构
- 章节文件按需加载，未请求的主题不占用技能预算
- 兼容 Agent Skills 标准的多宿主（Copilot CLI/Amp/Claude Code/Codex 等）
- MCP Search & Read 支持按题名/作者/ISBN/DOI 检索并逐章转换

## 适用场景

- 把技术书转成 skill，编码时让 agent 直接引用章节内容回答
- 将团队内部文档/运行手册合并为一个可查询的 skill
- 把论文集合与笔记合并为统一技能并随新材料更新

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L35:  Compile books and documentation into structured, on-demand agent skills.
> L95: Two halves: a deterministic Python **extractor** (document → clean text + metadata) and a spec-driven **generator**
> L60: Works with any host that supports the open Agent Skills standard — GitHub Copilot CLI, Amp, Claude Code, Codex, Her

## 星数曲线

```mermaid
xychart-beta
    title "virgiliojr94/book-to-skill 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 38850 --> 41027
    line [39031, 39105, 39167, 39213, 39294, 39387, 39511, 39627, 39693, 39760, 39827, 39943, 40094, 40175, 40229, 40272, 40317, 40377, 40423, 40513, 40562, 40586, 40628, 40682, 40723, 40784, 40846]
```

2026-11-26 39,031 → 2026-12-25 40,846（+1,815）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b52439d7a7b2` · [字段定义](../../DATASET.md)*
