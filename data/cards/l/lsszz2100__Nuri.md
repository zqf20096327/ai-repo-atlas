# lsszz2100/Nuri

⭐ 18 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lsszz2100/Nuri) · 个人维护 · 中文 README

**Windows 桌面 AI 浏览器：Agent 代你操作网页与 Windows 应用**

基于 Electron 与 Playwright 的 Windows 桌面浏览器，内置 Agent 循环：读取页面无障碍快照或截图，逐步执行点击、输入、填表、文件上传等操作，并可操作 Windows 程序与生成 Word/PDF 文档。AI 能力来自用户已有的订阅账号对应的官方 CLI（Claude Code、Codex CLI、Antigravity CLI），不使用按量付费 API key。支持子 Agent 并行、定时任务、任务历史导出；登录、密码等敏感操作可配置审批策略，本地数据不出机器。仅支持 Windows 10/11 64 位。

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

- 通过官方 CLI 复用用户订阅，不使用 API key
- 最多四个子 Agent 并行处理独立研究任务
- Agent 写 Playwright 脚本在受限进程中执行批量操作
- 审批策略控制支付/发帖/删改等风险操作

## 适用场景

- 让 Agent 代我比价、收集多页表格数据并导出 Excel
- 定时抓取新帖并自动汇总
- 边操作浏览器边操作 Windows 程序完成文档填写

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A desktop AI browser that does the work for you.**
> L22: - **It actually does the task.** Nuri is a real browser with an agent built in. The agent sees the page, decides th
> L76: │  Agent loop ── Playwright (CDP, 127.0.0.1) ──▶ built-in Chromium │

## 星数曲线

```mermaid
xychart-beta
    title "lsszz2100/Nuri 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-25", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-12-18 19 → 2026-12-28 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d7242842f3cb` · [字段定义](../../DATASET.md)*
