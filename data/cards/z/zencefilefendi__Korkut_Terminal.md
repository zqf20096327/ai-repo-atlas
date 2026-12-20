# zencefilefendi/Korkut_Terminal

⭐ 3 · Rust · 推送 2026-11-06 · [GitHub](https://github.com/zencefilefendi/Korkut_Terminal) · 个人维护

**给 macOS Apple Silicon 用户的沙箱保护 AI 编码终端**

用 Rust 编写的 macOS (Apple Silicon) 终端，混合形态：日常交互终端 + 多智能体（Swarm）编码基地。核心机制包括 macOS sandbox-exec (Seatbelt) 内核隔离、危险命令的确定性 Rust 风险门与人工确认窗口、嵌入式 VT100 PTY、120 FPS 空间画布 TUI、korkutd 常驻后台服务器、本地 SQLite WAL + FTS5 记忆存储，零遥测。限制：依赖 macOS `sandbox-exec`，面向 Apple Silicon 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- macOS sandbox-exec (Seatbelt) 沙箱隔离与危险命令人工确认窗口
- 本地 Ollama 自动安装配置（Homebrew 安装、Metal 优化启动、按 RAM/磁盘选模型）
- APFS clonefile 零拷贝 Git Worktree 并行 Swarm 与文件冲突防护
- 120 FPS 空间画布 TUI 与嵌入式 VT100 PTY 全屏 TTY 切换

## 适用场景

- 我想在沙箱保护下让 AI 代理执行终端命令和写代码
- 我要离线免费地用本地模型做编码助手
- 我需要多个专家代理并行操作不同的 Git worktree

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Korkut Terminal v2.0**, macOS (Apple Silicon) için **Rust (`2024 Edition`)** ile sıfırdan inşa edilmiş; **120 FPS 
> L56: * `/ollama setup` *(veya otomatik başlangıç)* — Ollama yoksa Homebrew ile kurar, `ollama serve` sunucusunu Apple Si

## 星数曲线

```mermaid
xychart-beta
    title "zencefilefendi/Korkut_Terminal 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9e100e81002a` · [字段定义](../../DATASET.md)*
