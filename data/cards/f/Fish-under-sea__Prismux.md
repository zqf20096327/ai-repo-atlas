# Fish-under-sea/Prismux

⭐ 14 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Fish-under-sea/Prismux) · [官网](https://github.com/Fish-under-sea/Prismux#readme) · 个人维护 · 中文 README

**纯本地的多 Coding Agent CLI 编排工作台，24 小时闭环运行**

基于 Electron 44 + TypeScript + React 19 的桌面工作台，原生驱动 Claude Code、Codex、Antigravity、DeepSeek Harness、OpenCode、Pi 与 Google Gemini CLI 等多个 Coding CLI，保留上游身份与 Prompt Cache。核心机制包括 24 小时本地守护进程与持久主秘书、QQ/邮箱远程闭环与带熔断的夜间自动工场、单文件 SQLite（WAL+FTS5+sqlite-vec）记忆、用量账本与五大编排原语（终端池/交接/采集/钩子/Git Worktree 沙箱）。数据声明 100% 留驻本机、后端锁定 127.0.0.1；提供 Windows/macOS/Linux 安装包，官方插件默认不预装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生驱动 6+1 个 Coding Agent CLI，支持蜂群协作与 /handoff 上下文交接
- 24h 守护进程主秘书：QQ 私聊、白名单邮箱、夜间自动工场与高危审批回传
- 单文件 SQLite 混合记忆（FTS5 + sqlite-vec），零外部数据库依赖
- 0 Token 液态玻璃视觉壳与用量统计中心（53 周热力图、USD/CNY 定价）

## 适用场景

- 在同一界面并行管理多个 Coding Agent CLI 会话
- 通过 QQ 或邮箱远程审批与插话，夜间无人值守自动跑编码任务
- 在本地集中统计各模型 API 用量与缓存命中率

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: 围绕 24 小时持久主秘书、QQ / 邮箱远程闭环与夜间工场、单文件 SQLite 记忆、全景用量账本 与 0 Token 液态玻璃视觉壳 ，把碎片化的 Coding CLI 升级为全天候运转的个人 SuperAgent 中枢。
> L36: - **6+1 原生代理矩阵与纯本地零遥测**：同台并行 **Claude Code、Codex、Antigravity、DeepSeek Harness（`dsh`）、OpenCode、`Pi` 与官方 Google Gemin
> L94:  原生接入 Claude Code、Codex、Antigravity、DeepSeek Harness（<code>dsh</code>）、OpenCode、<code>Pi</code> 与 Google Gemini CLI

## 星数曲线

```mermaid
xychart-beta
    title "Fish-under-sea/Prismux 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-29"]
    y-axis "stars" 6 --> 15
    line [7, 8, 9, 10, 11, 12, 13, 14, 14]
```

2026-11-30 7 → 2026-12-29 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3cdc92cb432d` · [字段定义](../../DATASET.md)*
