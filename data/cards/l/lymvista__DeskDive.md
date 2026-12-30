# lymvista/DeskDive

⭐ 7,066 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://deskdive.dev/) · 组织维护 · 中文 README

**Rust 桌面控制工具：让 AI 模型/编码代理操控桌面，安全门控**

以单一 Rust 二进制（约 14.8-19.5 MiB）提供的 Linux/macOS/Windows 桌面自动化工具，让 AI 模型或编码代理通过 stdio MCP 获得屏幕捕获与输入控制能力。内置物理输入暂停、本地 Confirm 门控（MCP 无法绕过）、Guide/Watch 等模式边界，零遥测。支持接入 6 种编码代理 CLI、本地 Ollama 离线运行、云/实时 API，任一模型分 5 个角色路由。安装方式含脚本、cargo 源码与发布归档（SHA256 校验）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制 ≤25 MiB，无 Electron、无 GPU 要求
- 本地 Confirm 门控与物理输入暂停，安全检查在模型之外
- 6 种编码代理经 stdio MCP 接入，或反向启动 14+ agent CLI
- 本地 Ollama 路径可离线运行并设成本上限

## 适用场景

- 让 Claude Code/Codex 等代理直接查看并操作我的桌面应用
- 本地 Ollama 离线跑桌面代理，数据不出设备
- Guide 模式只标注不点击，指导我完成配置流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2: description: Native Rust desktop control for any AI model or coding agent on Linux, macOS, and Windows. One stripped
> L22: - **Plugs into your existing workflow.** Connect 6 coding agents over stdio MCP, launch installed agent CLIs from D
> L83: 1. **Give your coding agent desktop tools over MCP**: `deskdive connect claude-code` (also `codex`, `opencode`, `cu

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 13 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 7758
    line [140, 2104, 3115, 3893, 4400, 4955, 5363, 5806, 6099, 6339, 6503, 6661, 7066]
```

2026-12-17 140 → 2026-12-30 7,066（+6,926）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0250020d49db` · [字段定义](../../DATASET.md)*
