# AltanS/collie

⭐ 1,744 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AltanS/collie) · [官网](https://colliepwa.dev/) · 个人维护

**在手机上查看和回复终端 AI 编码代理的自托管 PWA**

开源（MIT）Web 应用，部署在用户自己的计算机上、与 Herdr 等多路复用器一同运行，把 Claude Code、Codex、OpenCode 等终端 AI 代理的会话显示在手机上：可阅读对话、以文本或语音回复、接收推送提醒、从手机启动新代理会话，并提供 WalkyTalky 会话间消息、Files 视图只读 git diff、Crews 多主机故障切换等。通过 Tailscale tailnet 限制访问，经浏览器添加到主屏幕安装，不上架应用商店；严格单用户设计，无多租户认证。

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

- 仪表盘优先显示等待输入的代理，代理提示转为可点按按钮
- Whistle 内置语音转文字引擎与推送通知（配置前保持 inactive）
- WalkyTalky 跨程序、跨机器在代理会话间收发消息并返回回执
- 支持 Herdr（完全支持）及 Herdr core/tmux/zellij/tuios/Tern/Rex（实验性）

## 适用场景

- SSH 掉线时在手机上继续管理 tmux 或 Herdr 中的 Claude Code 会话
- 代理暂停或完成时在手机上收到推送提醒并快速回复
- 从手机选择机器、目录和 git worktree 启动新代理

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L9: ColliePWA is an open-source (MIT) web app for your phone. It displays your terminal AI agents,
> L107: Collie is for developers running terminal-multiplexed AI agents who want phone access via a touch
> L10: including Claude Code, Codex and OpenCode, and lets you answer them remotely. You host it on your

## 星数曲线

```mermaid
xychart-beta
    title "AltanS/collie 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1597 --> 1755
    line [1610, 1624, 1636, 1644, 1648, 1653, 1660, 1665, 1669, 1677, 1683, 1688, 1692, 1698, 1711, 1717, 1719, 1722, 1726, 1730, 1735, 1734, 1737, 1739, 1742, 1742]
```

2026-11-08 1,610 → 2026-12-08 1,742（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f206966a15ff` · [字段定义](../../DATASET.md)*
