# malav2110/explain-diff-html

⭐ 26 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/malav2110/explain-diff-html) · [官网](https://malav2110.github.io/explain-diff-html/) · 个人维护

**给开发者把 PR/diff 变成可交互 HTML 讲解页的 agent 技能**

以 SKILL.md 格式分发的 agent 技能：指向 PR、分支或 commit 区间后，读取 diff、周边代码、调用方、相关定义、提交与文档，生成单个自包含 HTML 页面，含背景、直觉、按代码逻辑流排序的走读、五道测验题四个部分。输出双击即可打开，深浅色自适应，Mermaid 图需 CDN 网络。要求 git、gh（需认证）、node≥22.18，命令为 POSIX shell，Linux/macOS 直接运行，Windows 需 WSL 或 Git Bash。明确不做代码评审、不评判改动正确性，页面为单次快照不随后续提交更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成单个自包含 HTML 页面，四段结构（背景/直觉/代码走读/五题测验）
- 按请求流而非文件路径排序讲解，锚点在目标 ref 上经只读校验
- 安装器 skills 可达 79 个 agent（Claude Code、Codex、Cursor、Gemini CLI 等）
- Mermaid 图校验与来源标注（provenance line）

## 适用场景

- 评审前让 AI 帮我按逻辑流读懂一个大 PR
- 给新同事生成介绍某基础功能来源的历史 PR 讲解页
- 把事故报告/RCA 与 diff 一起喂给它，看故障与修复的关联
- 理解 agent 生成的大体量机器代码改动

## 场景标签

 · 领域:开发者工具/代码理解

## 证据(README 行号)

> L3: An agent skill that turns a code change into one self-contained HTML page that
> L107: Point it at a pull request, a branch, or a commit range. It reads the diff, then
> L204: npx skills add malav2110/explain-diff-html

## 星数曲线

```mermaid
xychart-beta
    title "malav2110/explain-diff-html 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-31"]
    y-axis "stars" 19 --> 27
    line [20, 22, 23, 24, 25, 26, 26]
```

2026-12-02 20 → 2026-12-31 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `93b57878f94e` · [字段定义](../../DATASET.md)*
