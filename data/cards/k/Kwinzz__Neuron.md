# Kwinzz/Neuron

⭐ 5 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Kwinzz/Neuron) · [官网](https://github.com/Kwinzz/Neuron/releases/latest) · 个人维护

**给 AI coding agent 用户的桌面控制台：并行管理多个命令行代理**

基于 Tauri 2（Rust+React）的桌面应用，在单一界面中驱动 Claude Code、Codex、Antigravity 及自定义 CLI 代理，提供并行会话、跨代理共享记忆（内置 MCP）、行内文件 diff、审批请求、订阅额度与成本统计、多设备配对远程控制。自身不含 AI 模型，运行用户设备上已安装的 CLI 并使用用户自己的订阅。支持 Windows 与 Linux（x86_64/ARM64），提供安装包、安装脚本与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理并行会话：流式输出、行内 diff、审批请求、Plan mode
- 通过内置 MCP 实现跨代理共享记忆，可从 claude.ai/ChatGPT/Gemini 导入
- 订阅额度窗口、token 计数与成本估算统计
- 6 位码配对实现多设备/无头服务器远程控制

## 适用场景

- 在同一界面并行运行 Claude Code、Codex 等多个编码代理
- 用桌面应用远程控制服务器或树莓派上的代理会话
- 跟踪各代理的 token 用量与订阅额度消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Desktop app that drives your command-line AI agents — **Claude Code**, **Codex**, **Antigravity (`agy`)** and custom
> L5: Neuron contains no AI of its own: it runs the CLIs installed on your devices, using your own subscriptions.

## 星数曲线

```mermaid
xychart-beta
    title "Kwinzz/Neuron 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-11-30 4 → 2026-12-23 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2a745e6d433f` · [字段定义](../../DATASET.md)*
