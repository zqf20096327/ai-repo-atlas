# LeoLin990405/oral-interview-transcription-skill

⭐ 20 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/LeoLin990405/oral-interview-transcription-skill) · 个人维护 · 中文 README

**面向口述史与播客从业者的访谈逐字稿去口语化整理流水线**

仓库提供两个 Agent Skills：`oral-history-master` 负责 Pass 1 去口语化整理，`oral-history-quality-guard` 按七个违规类别逐轮次做交付审计。核心机制包括：机器可读的 `term_lock` 术语契约（每块编辑前重读以抵抗上下文漂移）、带重叠的切分长文处理、一致性检查与忠实度检查两道确定性闸门，以及基于真实 diff 生成 Markdown/HTML/Word 修订的审阅包。核心管线仅用 Python 3.9+ 标准库，python-docx/openpyxl 为可选依赖。仓库明确声明机械检查为启发式，最终忠实度判断需人工复核，不做出版级编辑（Pass 2 另行执行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 术语表、语气配置与编辑开关以机器可读 `term_lock.md` 契约固化
- 一致性检查与忠实度检查双重确定性闸门（长度比、新增数字/专名、被删的不确定表述）
- 由同一 diff 生成 Markdown 对照、HTML 审阅与 Word 修订稿
- 本地运行、仅用标准库，无需模型调用即可跑通确定性流程

## 适用场景

- 整理口述历史访谈的逐字稿，产出供受访者签署的 Pass 1 稿
- 播客访谈文字稿的去口语化编辑与逐轮次忠实度审计
- 数字人人文研究中的访谈文本整理方法论实践

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L18: > **Current state.** The repository ships two Agent Skills — `oral-history-master` (the Pass 1
> L128: |Agent skill (recommended)|The agent performs surveyor and editor judgments, calls the scripts between steps, and 

## 星数曲线

```mermaid
xychart-beta
    title "LeoLin990405/oral-interview-transcription-skill 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-21"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-22 19 → 2026-12-21 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e55d61ae72f7` · [字段定义](../../DATASET.md)*
