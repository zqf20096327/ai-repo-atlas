# virgiliojr94/book-to-skill

⭐ 40,094 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/virgiliojr94/book-to-skill) · 个人维护

**把书籍与文档转成 Agent Skills 供各 AI agent 按需调用的工具**

由一个确定性 Python 抽取器与规格驱动的生成器两部分组成：先从 PDF/EPUB/DOCX/Markdown 等格式抽取文本与元数据，再由宿主 agent 按 SKILL.md 规格把书籍蒸馏为结构化技能（章节文件、术语表、模式与速查表），写入跨 agent 的 skills 目录，供 GitHub Copilot CLI、Claude Code、Codex、OpenCode 等支持 Agent Skills 标准的宿主按需加载。支持本地文件模式与经 MCP 的远程搜索模式；扫描版 PDF 需先自行 OCR；依赖可选抽取工具（poppler、docling 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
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

- 输出 SKILL.md + 按需加载的章节文件、术语表、模式与速查表
- 支持 GitHub Copilot CLI / Claude Code / Codex / OpenCode 等多宿主的 Agent Skills 标准
- Search & Read 模式经 MCP 按标题/作者/ISBN/DOI 搜索并逐章转换，本地路径零外发网络请求
- 确定性 Python 抽取器按格式自动选择工具（poppler/docling/ebooklib 等）

## 适用场景

- 把技术书转成技能后让编码 agent 按章节回答问题
- 将内部文档、架构决策记录折叠成团队可查询的技能
- 把论文集与笔记合并为单个统一技能随新资料更新
- 复用品牌手册、RFC 等常查文档作为 agent 参考知识

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12:  Turn any technical book, document folder, or collection of sources into a unified agent skill — ready to study, re
> L35:  Compile books and documentation into structured, on-demand agent skills.
> L95: Two halves: a deterministic Python **extractor** (document → clean text + metadata) and a spec-driven **generator**

## 星数曲线

```mermaid
xychart-beta
    title "virgiliojr94/book-to-skill 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 37448 --> 40334
    line [37688, 37777, 37868, 37970, 38129, 38281, 38390, 38483, 38570, 38639, 38750, 38873, 39031, 39105, 39167, 39213, 39294, 39387, 39511, 39627, 39693, 39760, 39827, 39943, 40094, 40094]
```

2026-11-12 37,688 → 2026-12-11 40,094（+2,406）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `6ba4dfc50832` · [字段定义](../../DATASET.md)*
