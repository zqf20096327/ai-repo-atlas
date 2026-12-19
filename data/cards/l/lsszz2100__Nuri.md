# lsszz2100/Nuri

⭐ 19 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/lsszz2100/Nuri) · 个人维护 · 中文 README

**Windows 桌面 AI 浏览器：代理替你完成网页与文档任务**

基于 Electron 与内置 Chromium 的桌面浏览器，内置 agent 循环：读取页面无障碍快照（含 iframe）或截图，逐步执行点击、输入、填表、文件上传，并可操作 Windows 应用与生成 Excel/CSV/Markdown/Word/PDF 文档。复用用户已订阅的官方 AI CLI（Claude Code、Codex CLI、Antigravity CLI），不使用按量付费 API key；支持最多四个并行 sub-agent、Playwright 脚本批量任务、定时任务与审批策略。仅支持 Windows 10/11 64 位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 通过 Playwright(CDP) 驱动内置 Chromium，逐步执行并可视化
- 复用 Claude Code / Codex CLI / Antigravity CLI 订阅，不使用 API key
- 最多四个并行 sub-agent 与 Playwright 脚本批量执行
- 审批策略分级：always ask / 自动批准 / 阻止

## 适用场景

- 让 agent 代为浏览网页、比较价格、汇总表格
- 跨浏览器、Windows 应用与文档写作的长任务自动执行
- 定时抓取新内容并生成报告

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A desktop AI browser that does the work for you.**
> L21: - **It actually does the task.** Nuri is a real browser with an agent built in. The agent sees the page, decides th
> L22: - **Your own AI subscription.** Nuri drives the official command-line tools you already pay for: Claude (Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "lsszz2100/Nuri 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-18 19 → 2026-12-19 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `73ce91fef3f8` · [字段定义](../../DATASET.md)*
