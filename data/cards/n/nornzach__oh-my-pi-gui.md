# nornzach/oh-my-pi-gui

⭐ 275 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码 Agent 的桌面 GUI：并行会话与多 Bot 管理**

基于 Electron/React 的桌面应用，为 omp 编码 Agent 提供图形界面：并行会话标签、Git worktree 隔离、可视化的工具调用与 diff 审查、模型/提供商管理（OAuth、API key、自定义 OpenAI/Anthropic 端点）以及 30 天用量与成本统计。Bots 模块支持编排 Chief 与子 Bot 的多 Agent 团队，含持久记忆、定时例程、文件监听、Webhook 触发与 MCP 连接器，可本地（零 Docker）、本地 Docker 或 SSH 远程运行。安装包内置编译好的 agent 二进制，无需单独安装 omp/Bun/Node；与 TUI 共享 ~/.omp 配置与会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行会话标签与 Git worktree 隔离运行、分屏对比
- Bots 多 Agent 团队：Chief 编排、子任务委派、群聊房间与持久记忆
- Settings 内直接管理 OAuth/API key/自定义 OpenAI/Anthropic 端点
- 30 天成本与成功率统计，支持 HTML/Markdown/JSON/PDF 导出

## 适用场景

- 在同一桌面端并行运行多个编码 Agent 会话并审查改动
- 组建带预算与审批策略的多 Bot 团队处理项目任务
- 统一管理各模型提供商的账号、密钥与用量开销

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # omp GUI
> L21: Built on omp, this Electron desktop app bundles its own compiled agent binary: **users of the DMG, NSIS, portable, 
> L62: |**Models, Roles & Providers**|Sign in via OAuth, manage API keys, add custom OpenAI/Anthropic endpoints with auto 

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 205 --> 278
    line [211, 215, 221, 223, 228, 235, 237, 240, 239, 241, 243, 249, 251, 253, 255, 257, 259, 258, 259, 263, 271, 272, 272]
```

2026-12-03 211 → 2027-01-02 272（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8743062ad045` · [字段定义](../../DATASET.md)*
