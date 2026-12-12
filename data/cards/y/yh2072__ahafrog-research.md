# yh2072/ahafrog-research

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/yh2072/ahafrog-research) · 个人维护 · 中文 README

**给科研人员的人机协同文献研究工作台**

一个从 Zotero fork 而来的开源桌面科研应用（macOS），把文献检索、阅读、写作、绘图、代码放在同一项目中，覆盖 find → read → produce → code 流程。AI 功能以提案形式给出，由用户逐条接受或拒绝；论文相关的 AI 陈述可链接回原文页面核对。项目以普通文件夹保存，产出仍是 .md/.tex/.svg/.docx/.py 文件。多数 AI 功能需配置模型，编辑、引用、主图检测等可离线完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zotero fork 的 macOS 桌面应用，检索覆盖 OpenAlex、Semantic Scholar、Crossref
- AI 改动以提案/修订形式呈现，用户逐条接受或拒绝
- PDF 划词改写、翻译、练习，长论文用关键词加向量检索全文
- 内置检测器离线找出论文主图，支持 25 个 LaTeX 模版与 12 个 Word 模版

## 适用场景

- 用自然语言描述需求检索并筛选文献
- 阅读时逐段翻译、改写并生成练习题
- 从项目论文生成组会幻灯片与文献综述
- 在 LaTeX 编辑器中获得报错解释与 AI 修复提案

## 场景标签

`科研工具` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: *A desktop research app forked from Zotero: find, read, understand, write, draw, code — in one project.*
> L23: > One research project means a dozen programs: one to search, one to read, one to translate, one for slides, one fo

## 星数曲线

```mermaid
xychart-beta
    title "yh2072/ahafrog-research 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1bae36d5d48f` · [字段定义](../../DATASET.md)*
