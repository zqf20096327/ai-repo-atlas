# firslov/asHub

⭐ 139 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/firslov/asHub) · 个人维护 · 中文 README

**面向开发者的桌面 Agent 工作区：集中管理会话、模型与终端**

基于 agent-sh 的开源桌面工作区，把对话、模型、子 Agent、PTY 终端和项目文件组织在同一界面，提供可展开的执行日志查看思考与工具输出。支持自定义子 Agent 与 Python 工作流编排、项目管理工作流、归档历史、插件系统与后台模式；通过自带 API 凭证或 Codex 登录接入模型提供方。桌面安装包内置运行时，无需单独装 Node.js；源码运行需 Node 22/24。移动端可远程查看与续跑会话。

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

- 会话按项目组织，含任务进度、子 Agent 与 Python 工作流编排
- 可审查的执行：权限提示、变更预览、Work log 展开思考与工具输出
- 插件系统含语音输入、定时任务、设备互联（手机网页端访问）
- 桌面包内置运行时，支持 macOS/Windows/Linux 安装包与 macOS 一行脚本安装

## 适用场景

- 在一个桌面界面里管理多个项目的 Agent 编码会话
- 用自定义子 Agent 和工作流拆分并跟踪任务交付
- 手机上远程查看和继续电脑上运行的 Agent 对话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: asHub is an open-source desktop workspace powered by agent-sh. Keep conversations, models, subagents, terminals and
> L12: Available for **macOS (Apple Silicon / Intel), Windows x64 and Linux x64**. The desktop app and local browser view 
> L63: 2. Configure your provider and default model in the right panel, or use supported Codex sign-in

## 星数曲线

```mermaid
xychart-beta
    title "firslov/asHub 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-10 139 → 2026-12-09 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `410fc5562b0e` · [字段定义](../../DATASET.md)*
