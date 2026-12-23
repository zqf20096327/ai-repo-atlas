# AltanS/collie

⭐ 1,784 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AltanS/collie) · [官网](https://colliepwa.dev/) · 个人维护

**让开发者在手机上查看并回复终端 AI 编码代理的自托管 PWA**

一个 MIT 开源的移动端 Web 应用：在电脑上与 Herdr、Rex（实验性支持 Herdr core、tmux、zellij、tuios、Tern）一同运行，将终端中的 AI 代理会话投到手机主屏，可读取对话与屏幕、用文本或语音回复、接收推送通知、从手机启动代理会话。通过 Tailscale tailnet 提供服务，面向单用户，不经过应用商店；README 明确警告其提供远程 shell 访问且无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仪表盘优先呈现等待输入的代理，代理提示转为可点按钮
- WalkyTalky 跨程序与机器在代理会话间互发消息并返回回执
- 内置 Whistle 语音转文字引擎与推送通知
- Files 视图只读展示 git diff 与最新提交

## 适用场景

- SSH 断开后继续在手机上管理 tmux/Herdr 中的 Claude Code 会话
- 代理暂停或完成时接收推送并一键批准或回复
- 从手机选择机器、目录与 git worktree 启动新代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: ColliePWA is an open-source (MIT) web app for your phone. It displays your terminal AI agents,
> L107: Collie is for developers running terminal-multiplexed AI agents who want phone access via a touch
> L113: The setup assumes a **Tailscale tailnet**, with `tailscale serve` as the

## 星数曲线

```mermaid
xychart-beta
    title "AltanS/collie 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1683 --> 1793
    line [1692, 1698, 1711, 1717, 1719, 1722, 1726, 1730, 1735, 1734, 1737, 1739, 1742, 1744, 1748, 1754, 1757, 1763, 1768, 1769, 1772, 1773, 1778, 1782, 1784]
```

2026-11-24 1,692 → 2026-12-23 1,784（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ea6f48ee5da5` · [字段定义](../../DATASET.md)*
