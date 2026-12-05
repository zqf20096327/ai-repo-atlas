# seira-bot/seira

⭐ 97 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/seira-bot/seira) · [官网](https://seira.bot) · 组织维护

**把 20+ AI agent 引擎作为机器人团队运行在单一聊天应用中**

开源桌面应用（Windows/Linux/macOS），将本机已安装的 agent 程序（Claude Code、Codex、Gemini 等 30+ 引擎）以机器人形式汇聚到一个聊天界面，复用用户已有的账号与订阅。每个 bot 有独立名称、指令、模型与工作目录，支持群聊、任务移交、审批卡片、定时/事件自动化、MCP 应用连接与 Android 手机配对。架构上由本地 harness 服务器统一管理 agent 进程，也可通过 npm 包或 Docker 镜像部署到服务器自托管。README 声明项目处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 30+ 引擎接入：agent 程序、ACP 协议、API 及任意 OpenAI 兼容端点
- 审批卡片机制：shell 命令、文件编辑等风险步骤需用户允许或拒绝
- bot 团队协作：群聊、任务移交、并行分工、SKILL.md 技能文件
- 多形态分发：Store/安装包/AppImage/Flatpak/npm 服务器/Docker 镜像

## 适用场景

- 把已有的 Claude Code、Codex 等 agent 订阅整合到一个界面统一管理
- 通过审批卡片控制 agent 执行风险命令
- 在手机上查看 bot 进度并远程批准任务
- 在自有 VPS 上自托管 agent 团队服务器

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Your own team of AI agents in one chat app.
> L54:  Bots run on the agent programs on your computer: Claude Code, Codex, Gemini, Cursor, GitHub Copilot, and more.
> L155: Seira has more than 30 engines. Install an agent program and sign in, or add an API key.

## 星数曲线

```mermaid
xychart-beta
    title "seira-bot/seira 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 15 --> 104
    line [22, 24, 31, 36, 40, 47, 64, 70, 84, 89, 94, 97]
```

2026-11-22 22 → 2026-12-05 97（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `33111cd486a4` · [字段定义](../../DATASET.md)*
