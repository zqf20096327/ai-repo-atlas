# visserle/AnkiOps

⭐ 26 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/visserle/AnkiOps) · 个人维护

**给 Anki 用户的 Markdown 双向同步与 Git 协作工具**

AnkiOps 在 Anki 与文件系统之间建立双向桥接：每个卡组对应一个 Markdown 文件，笔记由分隔符划分，note_key 元数据在同步间追踪笔记。支持自定义笔记类型、媒体文件同步、双向同步命令（anki-to-files / files-to-anki），每次同步前自动创建 Git 快照。提供 GitHub 协作流程（publish/subscribe/pull request），以及可编程 LLM 任务对现有笔记做批量编辑（审校、翻译、修复 HTML）。通过 uv 从 PyPI 安装，需运行中的 Anki 与 Anki(Ops)Connect。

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

- Anki 卡组与 Markdown 文件的双向同步，数千条笔记亚秒级完成
- 自定义笔记类型，按字段标签自动推断，支持 Mermaid 图内挖空
- 每次同步前自动 Git 快照，可回滚
- 可编程 LLM 任务以 JSON 批量方式编辑笔记，并支持 GitHub 卡组协作

## 适用场景

- 在文本编辑器里用 Markdown 管理和编辑 Anki 卡组
- 用 Git 版本控制并跨机器同步卡片收藏
- 在 GitHub 上与他人协作维护共享卡组
- 用 LLM 批量审校、翻译或修复现有笔记内容

## 场景标签

 · 领域:知识管理/学习工具

## 证据(README 行号)

> L5: AnkiOps is a bidirectional bridge between Anki and the filesystem, where each deck becomes a Markdown file. This let
> L96: LLM tasks apply programmable edits to existing notes, from content review and grammar fixes to translation. In cont
> L183: If you want it simple, just prompt an LLM (Codex, Claude Code, etc.) to edit your Markdown files. If you want it i

## 星数曲线

```mermaid
xychart-beta
    title "visserle/AnkiOps 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-21", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1cd24aa62209` · [字段定义](../../DATASET.md)*
