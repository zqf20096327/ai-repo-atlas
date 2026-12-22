# lsszz2100/Nuri

⭐ 19 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lsszz2100/Nuri) · 个人维护

**Windows 桌面 AI 浏览器：代理代你在网页与本地应用中执行任务**

内置 Chromium 的桌面浏览器，集成浏览器代理：读取页面无障碍快照，执行点击、输入、表单填写、文件上传与 PDF/DOCX 等附件读取，结果可导出 Excel/CSV/Markdown；支持最多 4 个并行子代理、定时任务、Windows 程序操作与文档生成。引擎通过 Claude Code、Codex CLI、Antigravity CLI 等已订阅的官方命令行工具调用模型，不使用按量计费 API key；每步输出 JSON 动作，风险操作须经审批策略。仅支持 Windows 10/11 64 位。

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

- 代理读取页面无障碍快照并逐步执行点击/输入/表单操作
- 复用用户已订阅的 Claude Code / Codex CLI / Antigravity CLI，不消耗 API key
- 最多 4 个子代理并行，AI 编写的 Playwright 脚本在受限进程中运行
- 审批策略分级控制支付/发帖/删除等风险动作，引擎仅监听 127.0.0.1

## 适用场景

- 让代理代为比较多个网站的价格并汇总成表格
- 定时自动收集网页列表的新增内容
- 跨网页、Windows 程序与文档写作拆解并执行长任务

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
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-18 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d1dab846d4bc` · [字段定义](../../DATASET.md)*
