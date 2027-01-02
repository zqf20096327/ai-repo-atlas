# visserle/AnkiOps

⭐ 26 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/visserle/AnkiOps) · 个人维护

**将 Anki 卡组镜像为 Markdown 文件并双向同步的工具**

AnkiOps 在 Anki 与文件系统之间建立双向桥接：每个卡组对应一个 Markdown 文件，笔记以分隔符切分，标签自动推断笔记类型（问答/填空/选择/图片遮挡等），可自定义笔记类型。同步命令支持 Anki→文件与文件→Anki 双向操作，每次同步前自动创建 Git 快照；通过 GitHub 仓库与 pull request 实现卡组协作共享。内置可编程 LLM 任务模块，以 JSON 批量方式对笔记执行审校、翻译等编辑，仅支持 OpenAI response API。经 uv 从 PyPI 安装，运行需本机 Anki 与 Anki(Ops)Connect。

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

- 每个卡组对应一个 Markdown 文件，支持 Git 版本管理与双向同步
- 标签自动推断笔记类型，6 种默认类型且完全可自定义
- 基于 GitHub 仓库与 pull request 的卡组协作流程（publish/subscribe/submit）
- 可编程 LLM 任务以 JSON 批量编辑笔记，同步前自动 Git 快照

## 适用场景

- 在文本编辑器里管理 Anki 卡组并用 Git 追踪改动
- 通过 GitHub 与他人协作维护共享卡组
- 用 LLM 任务批量校对或翻译现有笔记
- 把已有 Anki 笔记导出为 Markdown 迁移到文件系统工作流

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: AnkiOps is a bidirectional bridge between Anki and the filesystem, where each deck becomes a Markdown file. This let
> L96: LLM tasks apply programmable edits to existing notes, from content review and grammar fixes to translation. In cont
> L102: For basic usage, you can use AnkiOps without the add-on. The add-on enables AnkiOpsConnect, which AnkiOps needs fo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9e5e482d1c91` · [字段定义](../../DATASET.md)*
