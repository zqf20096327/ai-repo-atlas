# xuzhougeng/WispStudy

⭐ 97 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/xuzhougeng/WispStudy) · [官网](https://citebox.app/) · 个人维护 · 中文 README

**本地优先的文献管理与阅读工具，集成 AI 筛选与问答**

用 Rust + GPUI 原生绘制的本地文献库：支持从 PubMed、Europe PMC、Crossref、arXiv 保存检索并批量导入，按 DOI/PMID/标题去重，导入 Zotero 记录与 PDF；每个文献库为独立文件夹，无账号无云端。AI 部分：助手逐篇阅读并给出带原文证据的筛选建议，支持对整个库或单篇提问、引用可点击定位到 PDF 页码与高亮句子、写作页分节生成与批注式修改，并记录每段作者与 AI 使用声明。需在设置中配置模型提供商（Claude API、OpenAI 兼容端点或 OpenAI Responses）。当前为 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：无账号无云端，每个文献库是一个独立文件夹
- 筛选建议附原文逐字引用证据，收录与否由用户确认
- 回答中的 [P3 p.5] 引用可点击打开 PDF 对应页并高亮
- 写作页支持分节写作、批注式修改、CRediT 与 AI 使用声明导出

## 适用场景

- 批量导入检索结果并让助手辅助筛选文献
- 对整个文献库提问并溯源到 PDF 原文页码
- 分节撰写论文并带引用插入文献库中的句子
- 多人协作维护同一文献库并同步稿件修改

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  A local-first literature library: collect, screen and read papers, and ask your library questions.
> L32: **🔒 Local-first: the papers are yours.** No account, no cloud. Each library is its own folder under the data direct
> L34: **🐋 Import broadly first, then let the assistant help you screen.** Save search queries for PubMed, Europe PMC, Cro
> L100: Asking, the library wizard, screening, translation and the model's sectioning on the Writing page need a model pro

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/WispStudy 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 26 --> 103
    line [32, 35, 37, 41, 48, 58, 61, 62, 65, 70, 79, 81, 87, 91, 95, 97, 97]
```

2026-11-26 32 → 2026-12-17 97（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `82db0a24cc20` · [字段定义](../../DATASET.md)*
