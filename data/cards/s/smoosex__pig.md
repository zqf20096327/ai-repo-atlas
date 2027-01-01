# smoosex/pig

⭐ 101 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/smoosex/pig) · [官网](https://smoosex.github.io/pig/) · 个人维护 · 中文 README

**基于 Pi SDK 的个人 Agent 桌面应用，统一管理会话与任务**

Pig 是构建在 Pi SDK 之上的个人 Agent 桌面应用（Electron），提供 Pi 风格的可遍历会话树，并增加 Bot 模式、persona/mood、两层记忆、多 Git worktree 并行工作流、交互式 UI、看板以及内置终端和浏览器供 agent 直接操作。会话在沙箱与审批门控的权限模式下运行（macOS Seatbelt/Linux Bubblewrap，Windows 为审批门控无 OS 沙箱）。支持 macOS 与 Windows 安装包，Linux 构建未测试。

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

- 每个分支隔离的 Git worktree，多 agent 会话可并行操作同一仓库
- 三层权限模式（default/read-only/full-access）配合沙箱与审批门控
- 跨项目 Bot 与看板，@提及项目并异步委派后台任务
- 两层记忆：观察式压缩长期线程，跨会话 Markdown 笔记与 Dream 整理

## 适用场景

- 在同一桌面应用中并行运行多个 agent 会话处理代码仓库
- 通过 Bot 跨项目委派后台任务并用看板跟踪
- 在受限沙箱权限下让 agent 安全执行 shell 与文件操作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: Pig is a personal agent desktop app built on the Pi SDK. It supports Pi-style traversable session trees while addin
> L79: - **Providers & Custom Gateways**: Built-in OAuth/API-key model providers plus custom OpenAI- and Anthropic-compati

## 星数曲线

```mermaid
xychart-beta
    title "smoosex/pig 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 6 --> 109
    line [14, 17, 22, 31, 42, 50, 64, 77, 80, 88, 101, 101]
```

2026-12-19 14 → 2027-01-01 101（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fd81460eef2f` · [字段定义](../../DATASET.md)*
