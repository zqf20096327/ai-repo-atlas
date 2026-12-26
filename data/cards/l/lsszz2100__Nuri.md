# lsszz2100/Nuri

⭐ 18 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lsszz2100/Nuri) · 个人维护

**Windows 桌面 AI 浏览器：代你操作网页与应用完成任务**

基于 Electron 的桌面浏览器，内置 agent 循环：读取页面无障碍快照或截图，逐步执行点击、输入、表单填写、文件上传，并可操作 Windows 程序与生成 Word/PDF 等文档。不调用按量计费 API，而是驱动用户已订阅的 Claude Code、Codex CLI、Gemini CLI。提供子 agent 并行、Playwright 脚本批量处理、定时任务、任务历史导出与按操作的审批策略。仅支持 Windows 10/11 64 位，需 Node.js 22+ 与至少一个已登录的 AI CLI。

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

- agent 读取页面无障碍快照（含 iframe）执行点击/输入/上传，无法读取时查看截图
- 驱动已订阅的 Claude Code、Codex CLI、Gemini CLI，不使用按量付费 API key
- 最多四个子 agent 并行分头研究，批量任务由 agent 编写 Playwright 脚本在受限进程运行
- 操作级审批策略与本地 token 鉴权，引擎仅监听 127.0.0.1

## 适用场景

- 让 AI 代读网页并整理成 Excel/CSV/Markdown 报表
- 跨多个网站比价等并行研究任务
- 定时执行周期性网页采集任务
- 后台操作 Excel、记事本等 Windows 程序完成文档工作

## 场景标签

`浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A desktop AI browser that does the work for you.**
> L22: - **Your own AI subscription.** Nuri drives the official command-line tools you already pay for: Claude (Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "lsszz2100/Nuri 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-12-18 19 → 2026-12-26 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf9762d7d807` · [字段定义](../../DATASET.md)*
