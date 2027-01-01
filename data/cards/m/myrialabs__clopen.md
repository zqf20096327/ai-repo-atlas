# myrialabs/clopen

⭐ 77 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/myrialabs/clopen) · [官网](https://clopen.myrialabs.dev) · 组织维护

**自托管的 AI 编程 agent 统一工作区，浏览器多端访问**

Clopen 是一个在本地电脑或服务器上运行、通过浏览器访问的 AI 编程 agent 工作区：一个界面接入 Claude Code、OpenCode、Codex、Copilot、Qwen Code 等 8 个 agent，支持每 agent 多账号、聊天中切换 agent、检查点回滚与逐行变更审查。同时内置文件编辑器、Git、终端、浏览器预览、数据库客户端、SSH、MCP 集成与 token 用量统计。要求 Bun.js 与至少一个受支持的 agent，agent 从设置面板按需安装并登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个界面接入 8 个编程 agent，支持多账号与聊天中途切换
- 检查点回滚恢复文件且不动 git 历史，逐行查看 AI 改动
- 统一管理 Skills/MCP 集成/权限，一次配置对所有 agent 生效
- 跨设备同步（手机/平板），支持 Telegram bot 与 Cloudflare 公网隧道

## 适用场景

- 在同一界面用多个 AI 编程 agent 开发项目
- 在手机上继续和查看电脑上运行的 agent 会话
- 管理个人与工作多个 agent 账号并跟踪 token 花费

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Clopen is a workspace for AI coding agents that runs on your own computer or server and opens in any browser. Chat 
> L94: - At least one supported AI agent — Claude Code, OpenCode, Codex, GitHub Copilot CLI, Qwen Code, Pi, Cline, or Grok

## 星数曲线

```mermaid
xychart-beta
    title "myrialabs/clopen 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-01"]
    y-axis "stars" 65 --> 78
    line [66, 67, 68, 69, 74, 76, 77, 77]
```

2026-12-03 66 → 2027-01-01 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `650d50e9d4c7` · [字段定义](../../DATASET.md)*
