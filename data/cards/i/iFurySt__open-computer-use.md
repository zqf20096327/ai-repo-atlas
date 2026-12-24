# iFurySt/open-computer-use

⭐ 3,345 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/iFurySt/open-computer-use) · 个人维护 · 中文 README

**以 MCP 封装的跨平台开源 Computer Use 服务**

将 Computer Use 能力封装为 MCP 服务的开源项目，供任意 AI agent 或 MCP 客户端在 macOS、Linux、Windows 上执行桌面操作。项目受 OpenAI Codex Computer Use 启发，基于系统 Accessibility 构建非侵入式 CUA。提供 npm 全局安装与 macOS Homebrew 安装，内置向 Codex 写入 MCP 配置的命令，并支持以 skill 形式安装到 Codex 与 Claude Code；macOS 运行时需授予辅助功能与屏幕录制权限，且要求 macOS 14.0 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装为 MCP 服务，任意 AI agent 或 MCP 客户端可接入
- 支持 macOS、Linux、Windows 跨平台运行
- 提供 install-codex-mcp 一键写入 Codex 配置
- 支持以 skill 形式安装到 Codex 与 Claude Code；macOS 支持 Locked Use

## 适用场景

- 为 Codex App/CLI 或 Gemini CLI 接入桌面 Computer Use 能力
- 跨平台自动化桌面操作流程
- macOS 锁屏后让 agent 临时解锁继续执行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: `open-computer-use` is an open-source `Computer Use` service wrapped as `MCP`. Any AI agent or MCP client can use i
> L14: This project was inspired by OpenAI's Codex Computer Use. It showed that non-intrusive CUA can be built on top of A

## 星数曲线

```mermaid
xychart-beta
    title "iFurySt/open-computer-use 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3024 --> 3367
    line [3052, 3072, 3085, 3096, 3106, 3114, 3124, 3147, 3153, 3164, 3171, 3178, 3186, 3210, 3224, 3231, 3234, 3242, 3260, 3273, 3289, 3298, 3307, 3310, 3321, 3328, 3339]
```

2026-11-25 3,052 → 2026-12-24 3,339（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1018abf8795c` · [字段定义](../../DATASET.md)*
