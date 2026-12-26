# denizgolbas/faustian

⭐ 3 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/denizgolbas/faustian) · [官网](https://denizgolbas.github.io/faustian/) · 个人维护

**macOS/Linux/Windows 编辑器，并行运行多个 AI 编码 agent**

基于 VSCodium 二次打包的代码编辑器，内置 agent 工作区：每个标签页运行一个编码 agent（Claude Code、Codex、Gemini CLI、OpenCode、DeepSeek、Antigravity、Grok），统一 diff、权限卡片与对话界面，支持多账号并存与用量统计。附带 QR 配对的手机端远程跟进、内置 MCP server 让 agent 互发消息、定时任务（含 allowlist 限制）、多机配对、iOS/Android 模拟器预览及 Docker 容器视图。需要 Node.js 22+ 并自行安装各 agent CLI 并登录。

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

- 一个标签页一个 agent，统一 diff 与权限卡片界面
- 同一 agent 多账号并存，卡片显示套餐与用量
- 内置 MCP server 支持 agent 互发消息与自建项目
- 手机 QR 配对与多机配对，端到端加密远程操控

## 适用场景

- 在同一编辑器中并排对比多个编码 agent 的输出
- 用手机随时查看进度并批准 agent 的权限请求
- 给 agent 设置定时任务在无人值守时运行
- 按账号统计各 agent 的 token 用量并导出报表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Run Claude Code, Codex, Gemini, OpenCode, DeepSeek, Antigravity and Grok side by side, one agent per tab, each with 
> L20: - **Agents that work together.** A built-in MCP server lets agents message and start each other, and create project

## 星数曲线

```mermaid
xychart-beta
    title "denizgolbas/faustian 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `328728ba15b2` · [字段定义](../../DATASET.md)*
