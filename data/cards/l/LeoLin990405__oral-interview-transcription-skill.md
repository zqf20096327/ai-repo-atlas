# LeoLin990405/oral-interview-transcription-skill

⭐ 21 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/LeoLin990405/oral-interview-transcription-skill) · 个人维护 · 中文 README

**给口述史/播客整理者的逐字稿去口语化 agent 技能流水线**

仓库提供两个 Agent Skills：`oral-history-master`（Pass 1 去口语化流水线）与 `oral-history-quality-guard`（七类违规交付审计），外加 13 个 Python 脚本、24 个 unittest 用例和合成端到端示例。核心机制包括机器可读的 `term_lock` 契约、分块长文编辑、跨块一致性检查与字级 diff 审阅包（Markdown/HTML/Word 修订）。核心流水线仅依赖 Python 3.9+ 标准库，本地运行；`python-docx`/`openpyxl` 仅在导入 .docx/.xlsx 时需要。仓库明确声明不处理音频、不承诺出版级质量，需人工与受访者复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 Agent Skills（Pass 1 流水线 + 质量审计）与 13 个确定性脚本
- 机器可读 term_lock 契约 + 分块处理抵抗上下文漂移
- 同一 diff 生成字级审阅包：Markdown/HTML/Word 修订
- 核心流水线仅用标准库、本地运行，无需模型调用即可复现 demo

## 适用场景

- 把口述史访谈逐字稿整理成保留口语特征的 Pass 1 初稿
- 处理播客访谈转写稿并逐字核对是否有编造或删改
- 数字人病学者的访谈资料整理与存档工作流

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **A methodology-grounded pipeline that turns verbatim interview transcripts into faithful, reviewable editorial draf
> L115: Both directories are Agent Skills with `SKILL.md` frontmatter. Copy them into the skills directory
> L18: > **Current state.** The repository ships two Agent Skills — `oral-history-master` (the Pass 1

## 星数曲线

```mermaid
xychart-beta
    title "LeoLin990405/oral-interview-transcription-skill 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c42806cace74` · [字段定义](../../DATASET.md)*
