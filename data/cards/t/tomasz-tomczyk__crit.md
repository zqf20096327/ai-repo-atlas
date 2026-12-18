# tomasz-tomczyk/crit

⭐ 1,424 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tomasz-tomczyk/crit) · [官网](https://crit.md) · 个人维护

**给 coding agent 的产出做浏览器内行级评论评审的本地工具**

单一二进制、本地运行的评审工具：对 agent 产出的计划 markdown、git diff、静态 HTML、Excalidraw 图以及运行中的 dev server（live 代理模式）分别提供对应的评审 UI，用户点击行或元素留下评论，agent 读取评论并迭代。通过 Claude Code 插件或各 agent 的 slash 命令集成，支持 story mode 生成分支/PR 章节式讲解（LLM 驱动，单独计费），支持将评审分享为公开 URL 并等待他人回复。评审文件存于本地状态目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类产出各有专属评审 UI：markdown 计划、diff、HTML、Excalidraw
- live 模式代理 dev server，在运行中的应用上叠加评论层
- crit share 生成公开评审 URL，可 --wait 等待他人回复并拉回结果
- story mode 对大分支生成章节化讲解，成本随变更复杂度变化

## 适用场景

- 让 agent 改完代码后跑 /crit，在浏览器里逐行批注再让它修改
- 评审 agent 写的实施计划文档而不是直接看代码
- 把评审链接分享给同事异步审批（Approve/Request changes）
- 在浏览器里点选页面元素给运行中的应用提修改意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Review your coding agent's plans, diffs and running apps in the browser. Click a line, leave a comment, and the agen
> L60: ### 2. Integrate with your agent
> L67: Crit also works with Cursor, GitHub Copilot, OpenCode, OMO, omp, Codex, Gemini, Qwen, Hermes, Windsurf, Cline, Grok

## 星数曲线

```mermaid
xychart-beta
    title "tomasz-tomczyk/crit 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1323 --> 1428
    line [1331, 1343, 1346, 1349, 1351, 1354, 1360, 1362, 1366, 1365, 1367, 1374, 1380, 1386, 1385, 1386, 1391, 1398, 1401, 1405, 1407, 1410, 1413, 1415, 1420]
```

2026-11-19 1,331 → 2026-12-18 1,420（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `143e4cf53d31` · [字段定义](../../DATASET.md)*
