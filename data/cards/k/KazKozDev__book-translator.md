# KazKozDev/book-translator

⭐ 149 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/KazKozDev/book-translator) · 个人维护

**本地 LLM 整本书翻译工具：术语表+逐章翻译+校对**

运行在用户自己电脑上的书籍翻译应用，基于 Flask 提供浏览器界面。上传 EPUB/PDF/DOCX/TXT 后按 Prepare→Start→Continue→Review→Download 流程工作：先用 GLiNER 与 BGE-M3 抽取并归并术语生成术语表，再按约 1200 字符的分块结合语境翻译，细化模型提出编辑并由校验器对照原文核查，质量检查含回译 chrF、LaBSE、COMET-Kiwi。支持 11 种语言互译、任务与术语表存于本地 SQLite、断点续翻。依赖 Python 3.11+ 与 Ollama 模型服务，PDF 扫描件需先 OCR，排版与图片在导入时丢失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动扫描人名/地名/组织生成可审阅术语表，支持跨章复用
- 草稿与细化译文并排对照的可编辑审校台
- 质量检查：遗漏、数字变更、术语违规、回译 chrF/COMET-Kiwi
- 本地 SQLite 存储任务，支持暂停后从 Archive 恢复

## 适用场景

- 把整本小说翻译成另一种语言并保持角色译名一致
- 敏感书稿全程用本地模型翻译不上云
- 审校时逐条核对编辑与原文再决定是否采纳

## 场景标签

 · 领域:翻译/内容工具

## 证据(README 行号)

> L3: Translate a whole novel on your own computer. Tolmach builds a glossary, translates chapter by chapter, and checks p
> L128: - **Prepare** — text harvesting and GLiNER collect candidates; BGE-M3 groups spelling variants; an instruct model 
> L131: - **Quality checks** — deterministic checks plus optional LLM judge, backtranslation chrF, LaBSE alignment, and CO

## 星数曲线

```mermaid
xychart-beta
    title "KazKozDev/book-translator 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20", "2027-01-02"]
    y-axis "stars" 138 --> 149
    line [139, 140, 141, 142, 143, 144, 146, 148, 148]
```

2026-12-03 139 → 2027-01-02 148（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3b0783c920b8` · [字段定义](../../DATASET.md)*
