# adroit-app/Adroit

⭐ 22 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/adroit-app/Adroit) · [官网](https://adroit-app.github.io/Adroit/) · 个人维护

**把多个编码 agent 会话统一接入与管理的 ACP 客户端**

基于 Agent Client Protocol（ACP）的编码 agent 会话管理客户端：将 Claude Code、Codex、Pi、OpenCode 等会话呈现在同一窗口，各会话以对话形式显示 agent 上报的内容。会话在其启动机器上运行，窗口关闭后继续，可从桌面应用、浏览器或命令行连接同一批会话；支持将服务器注册为系统服务。通过 Homebrew cask、deb/rpm 包与 Nix 安装，无 Windows 构建；0.12 重写后不导入旧版数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 ACP 统一接入 Claude Code、Codex、Pi、OpenCode 会话
- 会话在启动机器上持久运行，窗口关闭不中断
- 桌面应用、浏览器、命令行三种入口连接同一批会话
- 提供 brew cask、deb/rpm、Nix 三类安装途径

## 适用场景

- 在同一窗口并排查看和操作多个编码 agent 的会话
- 在手机浏览器上继续电脑上启动的 agent 会话
- 把 agent 会话服务器注册为系统服务长期运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Drive any coding agent over ACP, from the desktop or a browser, a phone's included.
> L10: Claude Code, Codex, Pi and OpenCode sessions stand side by side in one
> L12: Agent Client Protocol. Sessions run on the

## 星数曲线

```mermaid
xychart-beta
    title "adroit-app/Adroit 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 23
    line [15, 16, 21, 22, 22]
```

2026-12-04 15 → 2027-01-02 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e6559bffb946` · [字段定义](../../DATASET.md)*
