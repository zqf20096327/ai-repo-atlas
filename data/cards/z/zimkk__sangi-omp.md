# zimkk/sangi-omp

⭐ 3 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zimkk/sangi-omp) · [官网](https://github.com/zimkk/sangi-omp#readme) · 个人维护

**为 Oh My Pi AI 编码代理提供的 Rust 原生桌面 UI**

基于 Rust 与 Tauri v2 构建的 Oh My Pi（omp）桌面图形界面，通过每个标签页生成 `omp --mode rpc-ui` 进程并经 NDJSON stdio 通信，提供多标签并行 agent 会话、Git Worktree 隔离、Checkpoints & Rewind、Git Inspector 源码控制、内置 PTY 终端、MCP/Skills/规则管理器以及权限模式切换。支持多 provider OAuth 登录与本地 LLM 后端自动探测。提供安装脚本与各平台安装包，源码构建需 Rust、Bun 与 omp CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签并行 omp agent 会话，支持 Git Worktree 隔离与检查点回退
- 多 provider OAuth 同时接入（Claude/Codex/Google AI Ultra/agy/GitHub Copilot）
- 本地 LLM 自动探测：Ollama、LM Studio、llama.cpp、vLLM 及 OpenAI 兼容服务
- 内置 Git Inspector、PTY 终端与 MCP/Skills 管理器

## 适用场景

- 给终端里的 omp agent 配一个原生桌面图形界面
- 在多个仓库间并行运行多个 AI 编码会话
- 同时使用订阅 OAuth 和本地 LLM 并在会话中切换模型
- 在编码 agent 流程中管理 Git 提交与 MCP 服务器

## 场景标签

 · 领域:开发者工具/AI 编码代理客户端

## 证据(README 行号)

> L3: **A native, cross-platform desktop UI app for Oh My Pi (`omp`) — built in Rust.**
> L18: **Oh My Pi (`omp`)** is one of the most capable terminal AI coding harnesses available — with multi-provider OAuth,
> L20: **Sangi-omp** gives `omp` a dedicated, distraction-free native desktop cockpit without Electron bloat:

## 星数曲线

```mermaid
xychart-beta
    title "zimkk/sangi-omp 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `363fec91adb8` · [字段定义](../../DATASET.md)*
