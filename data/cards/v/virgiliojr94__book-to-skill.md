# virgiliojr94/book-to-skill

⭐ 41,474 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/virgiliojr94/book-to-skill) · 个人维护

**把书籍文档转成按需加载的 Agent 技能的转换工具**

book-to-skill 将技术书籍、文档文件夹或远程检索到的资料编译为符合 Agent Skills 标准的结构化技能：由确定性 Python 抽取器（PDF/EPUB/DOCX/MD 等 → 纯文本与元数据）加上由宿主 agent 按规范生成的技能文件（SKILL.md、按章文件、词汇表、模式清单、速查表）组成，写入跨 agent 的 ~/.agents/skills/ 目录。章节文件按需加载以控制 token 消耗。支持通过 MCP 的远程搜书（libgen-mcp），附带可选的本地 Web 界面 Book-to-Skill Studio。扫描版 PDF 需先自行 OCR；答案准确度尚未测量。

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

- 生成符合开放 Agent Skills 标准的技能，GitHub Copilot CLI、Claude Code、Codex 等宿主读取同一 SKILL.md 格式
- 章节文件按需加载，查询前不计入技能预算
- 确定性 Python 抽取器按格式自动选择工具（pdftotext/docling/ebooklib 等）
- 提供 MCP 远程搜书模式与可配置的 provider 白名单/黑名单策略

## 适用场景

- 把读过的技术书籍转成技能，让编码 agent 随时引用特定章节
- 把内部文档、架构决策记录折叠成一个可查询的技能
- 将论文集与笔记合并为统一技能并随新材料更新

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12:  Turn any technical book, document folder, or collection of sources into a unified agent skill — ready to study, re
> L97: Two halves: a deterministic Python **extractor** (document → clean text + metadata) and a spec-driven **generator**
> L62: Works with any host that supports the open Agent Skills standard — GitHub Copilot CLI, Amp, Claude Code, Codex, Her

## 星数曲线

```mermaid
xychart-beta
    title "virgiliojr94/book-to-skill 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39448 --> 41603
    line [39627, 39693, 39760, 39827, 39943, 40094, 40175, 40229, 40272, 40317, 40377, 40423, 40513, 40562, 40586, 40628, 40682, 40723, 40784, 40846, 40908, 40976, 41109, 41259, 41352, 41424, 41424]
```

2026-12-04 39,627 → 2027-01-02 41,424（+1,797）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c3940754f09e` · [字段定义](../../DATASET.md)*
