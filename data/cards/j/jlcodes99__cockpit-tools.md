# jlcodes99/cockpit-tools

⭐ 22,076 · Rust · 推送 2026-12-19 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**管理 20 种 AI IDE/CLI 账号的切换与配额监控工具**

一款通用 AI IDE 账号管理工具，覆盖 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、Qoder、Trae、Zed 等客户端，提供 OAuth/Token/JSON 导入、一键切号、配额与套餐展示、定时唤醒任务，以及各客户端的多实例并行运行与实例目录隔离。内置仪表盘汇总各平台账号状态；Codex 部分带本地 Rust 引擎 API 网关，兼容 Responses、Chat Completions、Claude、Gemini、Ollama 协议。支持 macOS、Windows、Linux 与 18 种语言界面。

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

- 支持 20 个 AI IDE/CLI 平台的账号导入、切换与配额监控
- 多账号多实例并行运行，实例目录与登录状态隔离
- Codex 本地 Rust 引擎网关兼容 Responses/Chat Completions/Claude/Gemini/Ollama 协议
- 定时唤醒任务与自动 token 刷新

## 适用场景

- 多个 AI IDE 订阅账号之间快速切换并监控剩余配额
- 同一台机器并行运行多个绑定不同账号的 IDE 实例
- 管理团队或个人的 AI 编程工具凭据与用量

## 场景标签

 · 领域:开发者工具/AI 编程辅助基础设施

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L93: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 
> L178: - **OAuth 授权**：支持 xAI 官方 OIDC device flow，在浏览器完成验证后自动保存账号

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 20023 --> 22262
    line [20209, 20251, 20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704, 21881, 21990, 22076]
```

2026-11-21 20,209 → 2026-12-20 22,076（+1,867）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4bd302359adf` · [字段定义](../../DATASET.md)*
