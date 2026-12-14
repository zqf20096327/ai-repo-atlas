# unisong/agent-title-sync

⭐ 6 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/unisong/agent-title-sync) · 个人维护 · 中文 README

**给多 AI Coding Agent 统一母语会话标题与实时任务状态的工具**

基于生命周期 Hooks / 原生插件 / MCP stdio 三种挂载方式的本地工具，为 Claude Code、Codex、Antigravity 等 8 个内置适配的 Agent 客户端在原生侧边栏写入母语标题与 ⏳/⏸️/✅/❌ 状态前缀。标题由后台异步读取整场对话弧线后调用任意 OpenAI 兼容模型生成，内置 keepTitle 防跑偏与手动改名锁定机制。纯 Node.js（>=22.5）标准库实现，零 npm 依赖，配置统一存放，支持历史会话标题批量清洗与快照回滚，卸载可无残留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hooks + 插件 + MCP 三种挂载方式，8 个 Agent 开箱即用适配
- 整场对话弧线抽样生成母语标题，keepTitle 机制防止顺口追问篡改主线
- 跨 Agent 统一 Web 管理台与 8 个 MCP 工具（查询/改名/锁定/批量清洗）
- 零第三方依赖，改前自动备份，一键无残留卸载

## 适用场景

- 同时开十几个 AI Agent 会话时分不清哪个在跑、哪个等确认
- 让英文自动标题变成中文/日文/韩文母语标题
- 批量清洗历史会话的英文或偏题旧标题
- 通过 MCP 在对话中直接查询与改名会话

## 场景标签

 · 领域:开发者工具/AI Agent 会话管理

## 证据(README 行号)

> L30: **Agent Title Sync 的解法：** 用**极轻量的生命周期 Hooks / 原生插件**在 `<100ms` 内实时接管状态前缀（`⏳ / ⏸️ / ✅ / ❌`），后台无窗口异步读取**整场对话全局脉络**调用任
> L50: 只要客户端支持 **Lifecycle Command Hooks（命令行钩子）**、**原生插件事件（Plugin Events）** 或 **MCP stdio** 任意一种挂载方式，都可以接入本工具：

## 星数曲线

```mermaid
xychart-beta
    title "unisong/agent-title-sync 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-13 6 → 2026-12-14 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `3e3e17e4360d` · [字段定义](../../DATASET.md)*
