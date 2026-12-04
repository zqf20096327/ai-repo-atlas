# virgiliojr94/book-to-skill

⭐ 39,627 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/virgiliojr94/book-to-skill) · 个人维护

**把技术书籍 PDF 编译成 agent 可按需加载的结构化技能**

book-to-skill 是一个转换工具：输入本地 PDF/EPUB/DOCX/Markdown 文件或文件夹，经确定性 Python 抽取器提取文本，再由宿主 agent 按 SKILL.md 规范生成为结构化技能（章节索引、词汇表、模式清单、速查表），输出到跨 agent 技能目录 ~/.agents/skills/。运行时 agent 按需读取章节文件作答，控制单次加载的 token 量。支持经 MCP 搜索远程书籍逐章转换；不自带任何书籍内容，本地处理不上传文件。通过 npx skills add 安装，兼容支持 Agent Skills 标准的多款 agent 宿主。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 6.3 天,年发版 5,49 位贡献者
- 涨星:近 1 天 **+125**(自 20261016 起算)
- 安装:pypi 包 `pypdf` 月下载 125,991,621

## 能力要点

- 将书籍/文档转换为 SKILL.md + 按需加载章节文件的结构化技能
- 支持 PDF/EPUB/DOCX/HTML/RTF/MOBI 等多格式，按书籍类型自动选择抽取工具
- Search & Read 模式经 MCP 按标题/作者/ISBN/DOI 搜索并逐章转换
- 输出到 ~/.agents/skills/ 供多款 agent 宿主原生发现

## 适用场景

- 把自己常翻的技术书编译成技能，编码时随问随查
- 把团队内部文档、runbook 折叠成一个可查询的技能
- 扫描版 PDF 先 OCR 后再转换为技能
- 把论文簇合并为统一技能并随新资料更新

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10:  Turn any technical book, document folder, or collection of sources into a unified agent skill — ready to study, re
> L58: Works with any host that supports the open Agent Skills standard — GitHub Copilot CLI, Amp, Claude Code, Codex, Her
> L93: Two halves: a deterministic Python **extractor** (document → clean text + metadata) and a spec-driven **generator**

## 星数曲线

```mermaid
xychart-beta
    title "virgiliojr94/book-to-skill 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 35596 --> 39993
    line [36651, 36700, 35962, 37332, 37545, 37606, 37688, 37777, 37868, 37970, 38129, 38281, 38390, 38483, 38570, 38639, 38750, 38873, 39031, 39105, 39167, 39213, 39294, 39387, 39511, 39627]
```

2026-11-01 36,651 → 2026-12-04 39,627（+2,976）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `dc1e338c3460` · [字段定义](../../DATASET.md)*
