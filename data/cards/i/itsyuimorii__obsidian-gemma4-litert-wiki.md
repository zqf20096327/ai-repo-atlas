# itsyuimorii/obsidian-gemma4-litert-wiki

⭐ 26 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/itsyuimorii/obsidian-gemma4-litert-wiki) · [官网](https://gemma-wiki-demo.vercel.app/tour.html) · 个人维护

**Obsidian 插件：本地运行 Gemma 4 E4B 把笔记变成可对话的 LLM wiki**

Obsidian 插件，通过 LiteRT-LM 与 WebGPU 在 Obsidian 进程内本地运行 Gemma 4 E4B（约 3 GB，一次性下载后离线推理），无需 API key、服务器或账号。按 Andrej Karpathy 的 LLM-wiki 模式在笔记之上构建独立 wiki 层：为每条笔记生成摘要卡片与索引、概念页、共享词表标签、关联链接，并提供来源核对、矛盾检测与 lint；支持对单条笔记、全库（先词法检索再回答）或 wiki 目录三种模式对话，还能生成测验与闪卡。仅支持桌面端、仅 Markdown 笔记，输出均为普通 Markdown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 LiteRT-LM + WebGPU 在 Obsidian 进程内本地推理，下载后完全离线
- 按 Karpathy LLM-wiki 模式构建独立 wiki 层，原始笔记不可被模型修改
- Vault 模式先词法检索原始笔记、附来源行，模型补充内容带警告标注
- 来源由插件列出而非模型引用，含 provenance 抽查、矛盾扫描与 log.md 操作记录

## 适用场景

- 在 Obsidian 中不联网、不上传笔记地与自己的知识库对话
- 为大量未读笔记批量生成摘要卡片、标签、链接与概念页
- 从已有笔记生成测验与闪卡用于复习
- 扫描笔记中的矛盾与过时内容

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn your notes into a living Karpathy LLM wiki. Chat with your vault, connect ideas, find gaps, and generate quizz
> L12:  Runtime: LiteRT-LM
> L23: **Gemma 4 E4B builds Andrej Karpathy's LLM wiki out of the notes you already have.**
> L31: - 💬 **Or just ask, without choosing** — Vault mode: every question searches your raw notes first. What they say com

## 星数曲线

```mermaid
xychart-beta
    title "itsyuimorii/obsidian-gemma4-litert-wiki 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-05", "2026-12-12", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 18 --> 27
    line [19, 20, 21, 22, 23, 24, 25, 26, 26]
```

2026-11-25 19 → 2026-12-24 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e16c868a1ee` · [字段定义](../../DATASET.md)*
