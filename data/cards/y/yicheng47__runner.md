# yicheng47/runner

⭐ 677 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**让多个终端编码 Agent 在同一任务中协作的桌面多路复用器**

Runner 是面向编码 Agent 的终端多路复用器：把 Claude Code、Codex、Antigravity CLI、pi 等命令行 Agent 放进同一桌面应用，每个 Agent 保留自己的 TUI 与快捷键。提供可复用 crew（角色、提示词与模型配置）、mission 任务分发与共享问答流、聊天与任务联动、文件与 Git diff 审阅、后台会话（runnerd）与手机远程查看。桌面应用以 Rust/GPUI/libghostty-vt 构建，会话历史保存在本机；另提供 runner CLI 与 iOS/Android 配套应用，云中继为邀请制内测。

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

- 一等支持的 Agent：Claude Code、Codex、Antigravity CLI、pi，另有社区与通用适配层级
- crew/mission 机制：多 Agent 角色分工、交接工作并在共享信息流中提问
- runner CLI 支持 --json 结构化输出，桌面应用关闭时仍可启动聊天与任务
- iOS/Android 通过本地网络或 Tailscale 端到端加密配对，可查看实时终端

## 适用场景

- 让 coder/reviewer 两个 Agent 组队在测试仓库中迭代完成编码任务
- 在桌面与手机之间跟进多个 Agent 会话与任务进度
- 用 crew 模板批量管理开发、写作、视频制作等场景的 Agent 组合

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Runner is a modern terminal multiplexer for coding agents.
> L105: |First-tier|Claude Code, Codex, Antigravity CLI, pi|The Runner team tests these integrations and tracks upstream C

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 564 --> 687
    line [574, 580, 583, 586, 591, 592, 596, 600, 601, 600, 602, 616, 620, 622, 626, 631, 621, 623, 629, 638, 641, 644, 648, 651, 660, 665, 677]
```

2026-11-27 574 → 2026-12-26 677（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8c56be17a31b` · [字段定义](../../DATASET.md)*
