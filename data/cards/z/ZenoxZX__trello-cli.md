# ZenoxZX/trello-cli

⭐ 58 · C# · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ZenoxZX/trello-cli) · 个人维护

**让 Claude Code 用自然语言管理 Trello 看板的 CLI 工具**

一个与 Trello API 通信的命令行工具，通过注册为 Claude Code 的 skill（SKILL.md/REFERENCE.md）使用户在对话中提及 Trello 即可列出看板、增改卡片、跨列表移动卡片、跟踪任务。安装脚本会自动装 .NET SDK、以 dotnet global tool 形式安装，并将 skill 复制到 ~/.claude/skills/；也支持手动源码构建。需要 Trello API key/token 认证，.NET 10.0+。不依赖 AI 也可直接使用其 CLI 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude Code skill 系统（SKILL.md）以自然语言触发 Trello 操作
- 支持卡片的创建、移动、更新与位置（--pos top/bottom/数值）管理
- 提供离线回归测试（拦截 HTTP、虚拟凭据）
- 同时支持脚本安装与源码手动构建

## 适用场景

- 在 Claude Code 对话中直接查看和增改我的 Trello 卡片
- 用自然语言把卡片移动到指定列表
- 为 Trello 配置 AI 助手的团队项目管理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: `trello-cli` is a command-line tool that communicates with the Trello API. Claude Code uses this tool to:
> L89: This repo uses Claude Code's **skill** system. Skills are configuration files that give Claude Code specialized cap
> L139: - .NET 10.0 or later

## 星数曲线

```mermaid
xychart-beta
    title "ZenoxZX/trello-cli 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-11 58 → 2026-12-10 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9ff5ee5d6c26` · [字段定义](../../DATASET.md)*
