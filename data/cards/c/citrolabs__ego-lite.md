# citrolabs/ego-lite

⭐ 29,492 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/citrolabs/ego-lite) · [官网](https://lite.ego.app) · 组织维护

**供 AI agent 并行运行浏览器自动化、共享登录态的浏览器**

ego lite 是一款为 AI agent 与用户共用设计的桌面浏览器：每个 agent 在独立的隔离 Space 中运行浏览器任务，用户可同时继续使用自己的标签页；通过 ego-browser 技能层，Claude Code、Codex、Cursor 等任意 agent CLI 可以以 JavaScript 工具（snapshot/fill/click/navigate 等）驱动页面。首次启动可迁移 Chrome 数据，使 agent 继承既有登录、Cookie、扩展与书签。提供 macOS 与 Windows 安装包，也可通过 npx 安装 ego-browser 技能；Linux 在路线图中。数据本地存储，MIT 许可（浏览器本体为单独的免费下载）。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 2.0 天,年发版 14,10 位贡献者
- 涨星:近 1 天 **+95**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 每个 agent 拥有独立隔离 Space，可与用户并行使用同一浏览器
- 代码式而非 CLI 式驱动：agent 直接编写调用 JS 工具的片段，单次执行多步任务
- 迁移 Chrome 数据后 agent 可使用既有登录、Cookie、扩展与书签
- 浏览器引擎内定制的页面 Snapshot，将页面转为结构化文本供纯文本模型读取

## 适用场景

- 让 Claude Code/Codex 等代理在后台完成网页操作任务而不占用我的浏览器
- 复用已登录账号让 agent 执行需登录的网页流程
- 多个 agent 并行抓取或处理多个网站

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: ego (lite) is a browser where you and your AI agents work in parallel. Your agents run their browser tasks in their
> L3: **The fastest browser for AI agents to run web automation**

## 星数曲线

```mermaid
xychart-beta
    title "citrolabs/ego-lite 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23657 --> 30022
    line [24187, 24509, 24664, 24795, 24858, 24924, 25301, 25808, 26082, 26284, 26381, 26481, 26694, 27097, 27381, 27513, 27613, 27757, 28002, 28133, 28372, 28561, 28693, 28877, 29097, 29306, 29492]
```

2026-11-25 24,187 → 2026-12-24 29,492（+5,305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e2853ba741f0` · [字段定义](../../DATASET.md)*
