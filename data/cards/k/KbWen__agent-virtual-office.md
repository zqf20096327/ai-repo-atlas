# KbWen/agent-virtual-office

⭐ 88 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KbWen/agent-virtual-office) · 个人维护 · 中文 README

**浏览器中的像素办公室：实时可视化 AI 编码 agent 状态**

Node.js/React 19 构建的浏览器端可视化工具，将 Claude Code、Codex、Gemini CLI 等编码 agent 显示为像素办公室中的角色，状态来自 agent 通过 hooks、HTTP Status API 或文件监听上报的工具事件。提供 Classic/Pixel 两种外观、角色互动（点击/戳/明信片）与活动列表。不托管后端、无数据库或 WebSocket；GitHub dev 启动器无鉴权且默认暴露到 LAN，需用 --no-host 限定本地。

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

- 通过 Claude Code/Codex/Gemini CLI 生命周期 hooks 自动上报状态
- 任何工具可经 HTTP POST /api/status 手动上报
- Antigravity 桌面版只读观察本地 transcript.jsonl（需 Node.js ≥ 22）
- 支持 npx 直接从 GitHub 仓库运行，无 clone 无安装

## 适用场景

- 编码时在浏览器或 IDE 侧栏看到 agent 的当前状态
- 为团队部署一个共享的 agent 活动面板
- 通过 hooks 一条命令接入 Claude Code 项目

## 场景标签

 · 领域:开发者工具/agent 可视化

## 证据(README 行号)

> L104: ## Connect Your Agent
> L106: The office reacts to any tool that can send an HTTP request:
> L115: - **Claude Code** → `npx github:KbWen/agent-virtual-office setup` for lifecycle hooks.

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agent-virtual-office 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 74 --> 89
    line [75, 76, 77, 78, 79, 80, 82, 84, 85, 87, 88]
```

2026-11-25 75 → 2026-12-24 88（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d134e83b696` · [字段定义](../../DATASET.md)*
