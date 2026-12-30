# jlcodes99/cockpit-tools

⭐ 22,986 · Rust · 推送 2026-12-29 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**AI IDE 多账号管理工具：切号、配额监控与多开**

桌面端账号管理工具，覆盖 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy（含 CN）、Qoder、Trae、Zed 等 20 个左右的 AI IDE/CLI 客户端。功能包括 OAuth/Token/JSON 导入账号、一键切号、按平台展示配额与套餐类型、定时唤醒任务、应用多实例并行运行与实例目录隔离。Codex 部分附带本地 API 服务（Rust 引擎），支持 Responses、Chat Completions、Claude、Gemini、Ollama 协议兼容与账号池轮转。支持 macOS/Windows/Linux 与 18 种界面语言。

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

- 覆盖约 20 个 AI IDE/CLI 的账号导入、切号与批量管理
- 各平台配额监控、套餐识别与重置时间展示
- 应用多开：独立账号、独立目录与启动参数隔离
- Codex 本地 API 服务支持多协议兼容与账号池

## 适用场景

- 同时使用多个 AI IDE 订阅账号并快速切换
- 监控各平台配额剩余量与重置时间
- 为不同项目并行运行多个绑定不同账号的 IDE 实例

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L94: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 20502 --> 23211
    line [20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704, 21881, 21990, 22076, 22165, 22278, 22391, 22503, 22622, 22707, 22780, 22837, 22986]
```

2026-12-01 20,727 → 2026-12-30 22,986（+2,259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `4a4f2055ab90` · [字段定义](../../DATASET.md)*
