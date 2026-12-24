# tomasz-tomczyk/crit

⭐ 1,456 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/tomasz-tomczyk/crit) · [官网](https://crit.md) · 个人维护

**给 AI 编码 agent 的计划/代码评审加浏览器 UI 的本地工具**

Crit 是一个本地运行的评审工具：把 AI 编码 agent 产出的计划（markdown）、代码 diff、静态 HTML、Excalidraw 图以及运行中的开发服务器代理后在浏览器中渲染，用户点击行或元素写评论，生成提示供 agent 读取并继续修改。以单一二进制分发，支持 brew/go/nix/AUR/Windows 安装，通过各 agent 的插件或斜杠命令集成，另提供 story mode 分章解读大 diff、async share 外部评审、评论 CLI、resume/status 等子命令。story mode 的 LLM 生成有额外花费。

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

- 针对 plan/diff/网页/HTML/Excalidraw 五类输出分别提供专属评审 UI
- 单一本地二进制运行，无需部署
- 内嵌 /crit 斜杠命令形成『评审→反馈→修改』循环
- 支持 share 公开链接与 --wait 等待外部评审者回复

## 适用场景

- agent 写完计划或改完代码后逐行批注反馈
- 代理本地 dev server 直接在页面上指出 UI 问题
- 大分支/PR 用 story mode 分章理解改动结构
- 把评审链接分享给同事异步审批后再交给 agent

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Review your coding agent's plans, diffs and running apps in the browser. Click a line, leave a comment, and the agen
> L67: Crit also works with Cursor, GitHub Copilot, OpenCode, OMO, omp, Codex, Gemini, Antigravity, Qwen, Hermes, Windsurf

## 星数曲线

```mermaid
xychart-beta
    title "tomasz-tomczyk/crit 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1344 --> 1464
    line [1354, 1360, 1362, 1366, 1365, 1367, 1374, 1380, 1386, 1385, 1386, 1391, 1398, 1401, 1405, 1407, 1410, 1413, 1415, 1420, 1424, 1426, 1438, 1445, 1449, 1454]
```

2026-11-25 1,354 → 2026-12-24 1,454（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `14ce4ff8aa85` · [字段定义](../../DATASET.md)*
