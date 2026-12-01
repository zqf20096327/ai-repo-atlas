# DIYgod/pinky

⭐ 2,887 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 MCP agent 在你审批下操作 iPhone/Android 手机**

Pinky 是一个跨平台桌面应用（macOS/Windows/Linux），通过 MCP 让任意 agent（如 Claude Code、Codex、Cursor 或任意脚本）操作真实的 iPhone 或 Android 手机：用户在电脑上观看镜像、审批风险步骤、随时接管并查看带截图与录屏的操作记录。审批规则由 Pinky 的网关强制执行，银行/钱包/密码管理应用默认对 agent 不可见。手机端 App 也可选模型独立执行任务，支持定时任务与记忆。当前状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 任意 MCP agent 一键接入，同一电脑或经 HTTP 连接
- 网关侧强制审批：支付/发送/删除等操作等待用户点击，agent 无法自行批准
- Android 13+ 提供隐藏第二屏幕，手机主屏可继续使用或锁屏
- 每次运行生成含步骤描述、截图与录屏的 HTML 报告，数据留在本地

## 适用场景

- 让 agent 在我的手机上代为完成操作，风险步骤由我点击确认
- 在电脑上远程查看并接管手机上 agent 的执行过程
- 无电脑时用手机 App 配自选模型直接执行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any
> L12: - **Pinky on the phone, no computer needed.** Pinky's app on Android and iPhone does tasks by itself with a model y

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 17 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1998 --> 2967
    line [2078, 2139, 2208, 2287, 2373, 2458, 2535, 2585, 2637, 2675, 2717, 2782, 2809, 2837, 2867, 2887, 2887]
```

2026-11-13 2,078 → 2026-12-01 2,887（+809）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `63e9114a344d` · [字段定义](../../DATASET.md)*
