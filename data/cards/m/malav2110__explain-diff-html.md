# malav2110/explain-diff-html

⭐ 25 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/malav2110/explain-diff-html) · [官网](https://malav2110.github.io/explain-diff-html/) · 个人维护

**把 PR 与代码 diff 转成可交互 HTML 讲解页的 agent 技能**

以 agent 技能形式分发（SKILL.md 格式），面向开发者在 Claude Code、Codex、Cursor 等多类编码 agent 中使用：输入 PR、分支或 commit 范围，读取 diff、周边代码、调用关系与文档，生成单文件 HTML 讲解页，含背景、直觉、按代码逻辑流排序的走读和五道选择题测验；带 file:line 锚点校验与 Mermaid 图验证。产物为自包含页面，除 Mermaid CDN 外无需网络。限制：只解释变更、不做评审结论，页面是单次快照不随新提交更新。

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

- 按请求/逻辑流而非文件名顺序组织代码走读
- 生成自包含单文件 HTML，双击打开、支持深浅色主题、离线可用（Mermaid 除外）
- 带 file:line 锚点与 Mermaid 来源的构建期校验流程
- 一个 npx 命令安装到检测到的多类 agent（79 个）

## 适用场景

- 评审 PR 前先读一份逻辑流讲解页
- 新员工从基础性历史 PR 快速上手代码库
- 结合事故报告/RCA 理解 bug 与修复的对应关系
- 理解 AI 生成的大体量变更

## 场景标签

 · 领域:开发者工具/代码理解

## 证据(README 行号)

> L3: An agent skill that turns a code change into one self-contained HTML page that
> L4: teaches a reader what changed and why. It runs in Claude Code, Codex, Cursor,
> L107: Point it at a pull request, a branch, or a commit range. It reads the diff, then

## 星数曲线

```mermaid
xychart-beta
    title "malav2110/explain-diff-html 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 26
    line [20, 22, 23, 24, 25, 25]
```

2026-11-24 20 → 2026-12-23 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6e3075b6130b` · [字段定义](../../DATASET.md)*
