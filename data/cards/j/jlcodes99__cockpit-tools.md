# jlcodes99/cockpit-tools

⭐ 22,278 · Rust · 推送 2026-12-21 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**给重度 AI IDE 用户管理多账号、配额与多开的桌面工具**

面向同时使用多个 AI 编程工具的用户，将 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy 等 20 个客户端的账号集中到统一界面：支持 OAuth/Token/JSON 导入、一键切号、配额与套餐查询、应用多实例并行、唤醒任务与会话续跑。内置 Rust 引擎提供本地 API 网关，兼容 Responses/Chat Completions/Claude/Gemini/Ollama 协议，支持账号池与自动续接上下文。官方支持 macOS、Windows、Linux，界面支持 18 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,78 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 20 个 AI IDE/CLI 客户端的统一账号管理与切号注入
- 配额监控、套餐识别与定时唤醒任务
- 应用多开：独立账号、独立目录与参数隔离
- Rust 本地网关兼容 Chat Completions、Claude、Gemini、Ollama 协议

## 适用场景

- 同时持有多个 Cursor/Copilot/Windsurf 账号，按项目切换使用
- 监控各 AI IDE 的配额用量与重置时间
- 为不同项目并行运行多个绑定了不同账号的 IDE 实例
- 将 Codex/Grok CLI 账号接入本地 API 网关统一调度

## 场景标签

 · 领域:开发工具/AI 编程辅助

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L94: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 20082 --> 22477
    line [20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704, 21881, 21990, 22076, 22165, 22278]
```

2026-11-23 20,281 → 2026-12-22 22,278（+1,997）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0c77bccf874c` · [字段定义](../../DATASET.md)*
