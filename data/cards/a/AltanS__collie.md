# AltanS/collie

⭐ 1,726 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AltanS/collie) · [官网](https://colliepwa.dev/) · 个人维护

**在手机上查看和回复终端 AI 编码代理的自托管 PWA**

开源（MIT）移动端 Web 应用，通过 Tailscale tailnet 访问自托管在电脑上的终端 AI 代理：显示仪表盘与会话，点击回复代理的提示按钮，支持语音听写（内置 Whistle 语音引擎）、推送通知、代理间消息（WalkyTalky）、从手机启动新代理、查看文件改动与 git diff。以 Herdr 为主要目标，tmux/zellij/Tuios/Tern/Rex 支持为实验性。通过浏览器安装到主屏幕，无应用商店、无账号，严格单用户设计。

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

- 仪表盘优先显示等待输入的代理，提示转为可点击按钮
- WalkyTalky 支持跨程序、跨机器的代理会话间消息与回执
- 内置 Whistle 语音转文字引擎，未配置前不激活
- 通过 install.sh 一键安装，二维码配对手机，MIT 开源

## 适用场景

- 在手机上远程回复运行在 tmux/Herdr 中的 Claude Code 会话
- 代理暂停或完成时接收推送提醒并用语音回复
- 从手机为指定目录和 git worktree 启动新代理
- 查看代理修改过的文件与最新提交 diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: ColliePWA is an open-source (MIT) web app for your phone. It displays your terminal AI agents,
> L107: Collie is for developers running terminal-multiplexed AI agents who want phone access via a touch
> L11: own computer alongside Herdr. Support for the new Herdr core,

## 星数曲线

```mermaid
xychart-beta
    title "AltanS/collie 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1425 --> 1753
    line [1479, 1495, 1502, 1516, 1529, 1545, 1452, 1610, 1624, 1636, 1644, 1648, 1653, 1660, 1665, 1669, 1677, 1683, 1688, 1692, 1698, 1711, 1717, 1719, 1722, 1726]
```

2026-10-28 1,479 → 2026-11-30 1,726（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e65e10c13e8b` · [字段定义](../../DATASET.md)*
