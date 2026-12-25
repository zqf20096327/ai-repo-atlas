# eddiearc/larkin

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/eddiearc/larkin) · [官网](https://idanlin.cc/work/larkin/) · 个人维护 · 中文 README

**把本地 Coding Agent 运行时接入飞书的本地宿主与仪表盘**

Larkin 是运行在本机的 Runtime Host：将 Codex、Claude Code、Pi、Cursor CLI、Antigravity CLI 五种外部安装的 coding agent 运行时接入飞书（Lark），提供会话与提醒的持久化、消息与交互卡片处理、内嵌本地仪表盘与 OpenTelemetry 链路追踪。它不自带模型运行时，也不存供应商凭据，需用户自行安装并登录所选 agent CLI；支持飞书与 Lark 双租户区分、Inbox 巡检（默认关闭）、tmux 后台 Bash（可选）与 Orca bot 适配。通过 npm 或独立二进制分发，支持 macOS/Linux/Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个本地进程接入五种 coding agent 运行时并连接飞书
- 会话与提醒跨运行持久化，含内嵌本地仪表盘
- OpenTelemetry 链路本地落盘，支持离线导出导入上传
- 可选 tmux 后台 Bash 工具与 Inbox 巡检（默认关闭）

## 适用场景

- 在飞书群里直接指挥本机的 Codex/Claude Code 等 agent 干活
- 通过本地仪表盘检查 agent 会话、唤醒与回复状态
- 需要链路追踪离线打包后在有网机器上上传的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Larkin is a local Runtime Host that connects Codex, Claude Code, Pi, Cursor CLI, and Antigravity CLI agent runtimes 
> L11: - At least one externally installed agent runtime on `PATH`, already logged in: `pi`, `codex`, `claude`, `cursor-ag
> L69: During setup, choose one of the five externally installed runtimes: Pi (`pi`), Codex (`codex`), Claude Code (`claud

## 星数曲线

```mermaid
xychart-beta
    title "eddiearc/larkin 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 100 --> 114
    line [113, 101, 101]
```

2026-11-26 113 → 2026-12-25 101（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4ca58fc7b69a` · [字段定义](../../DATASET.md)*
