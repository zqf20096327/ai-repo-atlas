# KbWen/agent-virtual-office

⭐ 89 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KbWen/agent-virtual-office) · 个人维护 · 中文 README

**在浏览器中以像素办公室形式实时展示 AI 编码 agent 状态**

基于 Node.js 与 React 19 的本地 Web 应用，将 Claude Code、Codex、Gemini CLI 等 agent 的工具报告映射为像素办公室中角色的工作/空闲/阻塞状态，支持 Classic 与 Pixel 两种视觉风格、繁体中文界面与 IDE 侧边栏查看。通过 npx 从 GitHub 仓库直接运行或 clone 后 npm 启动；默认仅监听本机，--host 开放局域网时可用 OFFICE_API_TOKEN 保护 API 写入，读取无鉴权。无托管后端、数据库或 WebSocket。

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

- 通过 setup 命令为 Claude Code/Codex/Gemini CLI 安装项目级生命周期 hooks
- 任何能发 HTTP 请求的工具都可通过 Status API 上报状态
- Antigravity 与 Gemini CLI 适配器只读本地 transcript，不发布提示词与文件内容
- 支持 Docker/远端部署文档、--port/--lang/--host 等 CLI 参数

## 适用场景

- 在浏览器里实时观察多个编码 agent 的工作状态
- 在 IDE 侧边栏查看 agent 名单与最近活动
- 团队部署共享 agent 状态看板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L117: The office reacts to any tool that can send an HTTP request:
> L126: - **Claude Code** → `npx github:KbWen/agent-virtual-office setup` for lifecycle hooks.

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agent-virtual-office 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 75 --> 90
    line [76, 77, 78, 79, 80, 82, 84, 85, 87, 88, 89]
```

2026-11-26 76 → 2026-12-25 89（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `68dc4589acbf` · [字段定义](../../DATASET.md)*
