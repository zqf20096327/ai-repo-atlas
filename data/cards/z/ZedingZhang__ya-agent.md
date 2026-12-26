# ZedingZhang/ya-agent

⭐ 24 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZedingZhang/ya-agent) · 个人维护 · 中文 README

**面向 DeepSeek 的桌面与 CLI 持久化 agent 应用**

Ya 是围绕持久命名 bot 而非一次性会话构建的 DeepSeek agent 客户端，提供 Electron 桌面应用与 CLI 两种界面，共享配置、认证与记忆。每个 bot 拥有独立会话历史、常驻指令、草稿与单文件夹访问授权；文件工具写入前展示 diff，shell 命令需单独确认。长期记忆存于可编辑的 ~/.ya/memory.md，支持子代理（最多 4 个并行只读）、SKILL.md 技能、最多 8 个 MCP 服务器、上下文满时摘要续接。提供 macOS/Linux/Windows 独立二进制及源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久命名 bot 替代一次性会话，历史与草稿跨重启保留
- 每 bot 单文件夹授权与写前 diff 审批，shell 命令独立确认
- 可编辑 Markdown 长期记忆（~/.ya/memory.md）
- 最多 4 个并行只读子代理，支持 MCP 工具与 SKILL.md 技能

## 适用场景

- 为重复性开发任务建立专用 bot 持续跟进项目
- 在授权文件夹内让 agent 修复代码并运行测试验证
- 用 CLI 一次性提问或管道输出 Markdown

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Ya is a desktop and CLI agent for DeepSeek built around **persistent named bots instead of disposable sessions**.
> L7: Rather than opening throwaway chat sessions, you keep dedicated bots for recurring jobs—each with its own name, opti
> L27: - **Desktop app & CLI:** both interfaces share config, auth, and memory; the Electron renderer has no direct Node.j

## 星数曲线

```mermaid
xychart-beta
    title "ZedingZhang/ya-agent 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b7eedfb1b912` · [字段定义](../../DATASET.md)*
