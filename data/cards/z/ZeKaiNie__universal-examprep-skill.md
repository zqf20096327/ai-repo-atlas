# ZeKaiNie/universal-examprep-skill

⭐ 738 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ZeKaiNie/universal-examprep-skill) · [官网](https://zekainie.github.io/universal-examprep-skill/) · 个人维护 · 中文 README

**面向学生的 AI 备考教练：从讲义题目逐题教学并溯源引用**

一个安装到 Claude Code、Codex、Cursor、Windsurf、Antigravity、Gem CLI 等 agent 的教学技能：读取用户的课件、作业与答案、往年试卷和公式表，按题目单元逐题讲解——每次回复先给公式出处（file p.N 标注）、再推导、附一条件变形题，并按评分标准逐行批改学生答案、记录错题。每条事实带页码引用，AI 补充内容用 🟡 标记。技能本体 14 文件约 160 KB，离线运行，仅需 Python 标准库与可选的 pypdfium2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个事实带 file p.N 来源引用，AI 补充与超纲答案分别用 🟡/⚠️ 标记
- 从公式表原始公式写起的教学流程，含一条件变形题与错题记录
- 📍 状态行跨会话保留进度，可在新对话中继续
- 离线运行，约 160 KB，无需 API key，声明可对抗课件中植入的提示注入

## 适用场景

- 期末复习时用自己的课件和往年题逐题刷题
- 考前让 AI 按评分步骤批改我的手写解答
- 用小模型运行低成本备考，生成小抄与复习计划
- 非母语学生做考试语言映射（关键词→可写句子）

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L5: An open-source tutoring skill for Claude Code, Codex, Cursor, Windsurf, Antigravity and Gemini CLI. Give it your sli
> L35: |**Every fact cited**|`file p.N` on each fact, 🟡 for what the AI added, ⚠️ for any answer your materials do not con
> L102: - **Small and safe.** The installed skill is 14 files, about 160 KB. It runs offline with the Python standard libr

## 星数曲线

```mermaid
xychart-beta
    title "ZeKaiNie/universal-examprep-skill 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 373 --> 771
    line [406, 525, 540, 556, 559, 562, 568, 574, 589, 594, 595, 603, 607, 610, 632, 677, 688, 693, 698, 706, 711, 716, 721, 723, 726, 738]
```

2026-12-01 406 → 2026-12-31 738（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e300c30c1292` · [字段定义](../../DATASET.md)*
