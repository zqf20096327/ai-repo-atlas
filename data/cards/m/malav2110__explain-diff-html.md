# malav2110/explain-diff-html

⭐ 27 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/malav2110/explain-diff-html) · [官网](https://malav2110.github.io/explain-diff-html/) · 个人维护

**把 PR/代码 diff 转成自包含 HTML 讲解页的 agent skill**

以 SKILL.md 格式分发的 agent skill：读入 pull request、分支或 commit 区间，读取 diff 及周边代码、调用关系、提交与文档，按代码的逻辑执行路径（而非 Git 文件顺序）生成四段式讲解页（背景、直觉、代码走读、五题测验），输出单文件 HTML，CSS/JS 内联，双击即可打开。生成页带 file:line 锚点校验与来源行。仅解释变更、不评审变更；需 git/gh/node，POSIX shell 环境，Windows 需 WSL 或 Git Bash。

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

- 按请求在系统中的路径排序讲解，而非按文件名顺序
- 输出自包含 HTML 页：四段结构+五题交互测验，支持明暗主题
- 对 target ref 重新校验每处 file:line 引用
- npx skills add 可装到 Claude Code、Codex、Cursor 等 79 个 agent

## 适用场景

- 评审 PR 前先获得按逻辑流讲解的页面
- 新员工通过历史 PR 了解代码库
- 阅读 AI 生成的大型变更
- 把事故报告/RCA 与 diff 关联起来讲解 bug 修复

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: An agent skill that turns a code change into one self-contained HTML page that
> L107: Point it at a pull request, a branch, or a commit range. It reads the diff, then
> L204: npx skills add malav2110/explain-diff-html

## 星数曲线

```mermaid
xychart-beta
    title "malav2110/explain-diff-html 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 25, 26, 27, 27]
```

2026-12-04 22 → 2027-01-02 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c08a439d9d69` · [字段定义](../../DATASET.md)*
