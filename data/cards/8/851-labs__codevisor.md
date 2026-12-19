# 851-labs/codevisor

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/851-labs/codevisor) · [官网](https://codevisor.dev) · 组织维护

**在原生 macOS 应用中运行多种 ACP 编码 agent 的客户端**

Codevisor 是一个原生 macOS 应用，用于在同一界面运行 Claude Code、Codex、Pi 及任何兼容 ACP（Agent Client Protocol）的编码 agent，支持连接本地与远程机器（Mac Mini、VPS 等），内嵌 Ghostty 终端。安装方式包括安装脚本（macOS 应用或 Linux 上的 Codevisor Server）、Homebrew cask 与磁盘映像拖拽安装；另提供 x64 Windows 上的 Codevisor Server 安装脚本。采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在同一原生应用中运行 Claude Code、Codex、Pi 及任意 ACP 兼容编码 agent
- 支持连接 Mac Mini、VPS 等远程机器
- 内嵌 Ghostty 终端
- 纯 Swift 实现，非 Electron，含 macOS/iPad/iPhone 多端

## 适用场景

- 在统一界面管理多台机器上的编码 agent 会话
- 通过远程连接在 VPS 或 Mac Mini 上运行编码 agent
- 在 macOS/iPad/iPhone 间同步查看同一 agent 对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L32: **Run Claude Code, Codex, Pi, and any ACP-compatible coding agent on your machines in one native macOS app.**
> L38: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "851-labs/codevisor 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-20 28 → 2026-12-19 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f5224a74e0a9` · [字段定义](../../DATASET.md)*
