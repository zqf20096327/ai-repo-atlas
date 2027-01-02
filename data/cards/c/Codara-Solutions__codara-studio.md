# Codara-Solutions/codara-studio

⭐ 98 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**开发者的 AI 编码 agent 桌面控制台：统一管理多个 agent 会话**

一个开源桌面应用（Electron），在单个窗口中运行并监督 Claude Code、Codex、Grok、Pi、Oh My Pi、Antigravity 等 AI 编码 agent 工具。核心机制：直接调用用户电脑上已装的 agent 工具及其已有账号订阅，不自带模型；同一会话可在聊天与终端间切换；支持 agent 互相调用（子代理）、共享任务列表（TASKS.md + verify.json 校验）、diff 审查、worktrees 并行工作、内置浏览器与 MCP server、SSH 远程工作区、手机配对访问。Linux 需自行从源码构建 AppImage。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在同一窗口运行多个本地已装的 agent 工具，复用用户已有账号
- 同一会话在 Chat 与 Terminal 间无缝切换，支持子代理协作与共享任务列表
- 内置浏览器与 MCP server，agent 可操作页面、读取控制台与网络
- SSH 远程工作区配合 tmux 可在断开后继续运行 agent

## 适用场景

- 同时监督多个 AI 编码 agent 的进度、用量与待审批事项
- 提交前用 diff 与 agent review 检查 agent 的改动
- 在手机上远程处理终端、文件与 pull request

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A free, open source desktop app for working with Claude Code, Codex, Grok, Pi,
> L24: Codara Studio puts them on one desk. It runs the agent tools already on your
> L27: work before you commit it. Studio has no model of its own to sell you.

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 69 --> 100
    line [71, 84, 97, 96, 97, 98, 98]
```

2026-12-16 71 → 2027-01-02 98（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `95df4f4959ac` · [字段定义](../../DATASET.md)*
