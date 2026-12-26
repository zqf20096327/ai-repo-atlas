# visserle/AnkiOps

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/visserle/AnkiOps) · 个人维护

**让 Anki 牌组变成 Markdown 文件并双向同步的工具**

AnkiOps 在 Anki 与文件系统之间建立双向桥接：每个牌组对应一个 Markdown 文件，可在任意文本编辑器中编写，用 Git 做版本控制，通过 anki-to-files / files-to-anki 两条命令双向同步笔记、模板、媒体文件。内置 7 种默认笔记类型并支持自定义模板与字段标签，自动推断笔记类型；支持通过 GitHub 仓库发布牌组并以 pull request 协作。LLM 任务以 JSON 批量方式对笔记做可编程编辑（审校、语法、翻译），仅支持 OpenAI response API。需 Anki 配合 AnkiConnect 或随附 add-on 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Markdown 文件与 Anki 牌组双向同步，含笔记类型与媒体文件
- note_key 稳定标识符跨同步追踪笔记，同步前自动 Git 快照
- 可编程 LLM 任务批量编辑笔记（审校/语法/翻译）
- GitHub 牌组发布与 pull request 协作流程

## 适用场景

- 在 VS Code 等编辑器里用 Markdown 管理记忆卡片
- 用 Git 跟踪牌组变更并与他人协作维护共享牌组
- 批量用 LLM 任务修正或翻译现有卡片内容

## 场景标签

 · 领域:知识管理/学习工具

## 证据(README 行号)

> L5: AnkiOps is a bidirectional bridge between Anki and the filesystem, where each deck becomes a Markdown file. This let
> L13: - ✨ Improve content with programmable LLM tasks
> L101: For basic usage, you can use AnkiOps without the add-on. The add-on enables AnkiOpsConnect, which AnkiOps needs fo

## 星数曲线

```mermaid
xychart-beta
    title "visserle/AnkiOps 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-27 24 → 2026-12-26 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `24d634004d96` · [字段定义](../../DATASET.md)*
