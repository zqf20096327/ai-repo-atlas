# sero-labs/sero

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sero-labs/sero) · [官网](https://sero-ai.dev/) · 组织维护

**给开发者的本地优先 AI agent 桌面工作台**

构建在 Pi coding agent 之上的本地桌面工作区，将聊天、终端、可视化浏览器、文件、插件与 agent 会话整合进一个 Electron+React 壳。支持 Apple Container/Docker/Host 三种运行时隔离执行项目，提供跨会话的项目级持久记忆、可自行构建的插件系统（React UI、Pi 工具、slash 命令、后台任务）。支持 macOS Apple Silicon、Linux x64/arm64、Windows x64 安装包，插件与运行时 API 仍在演进，五个 npm 包保持 0.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置可视化浏览器，agent 可检查页面、截屏并推理屏幕内容
- 自建插件：用 agent 循环生成插件并立即使用
- Apple Container/Docker/Host 运行时隔离的工作区执行
- 项目级持久记忆跨 agent 会话保留上下文

## 适用场景

- 在一个桌面壳内完成 agent 辅助的编码、浏览与调试
- 让 agent 检查本地运行的应用页面并截图分析
- 为 Pi agent 构建和分发带 UI 的插件
- 在本地隔离运行时中运行多个项目工作区

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  A local-first, agent-first desktop workspace for macOS, Linux, and Windows.
> L17: Sero is a **personal agent OS** built directly on the
> L20: Pi gives you the minimal, stable agent loop. Sero adds the always-on desktop
> L36: - **Runtime-backed workspaces** — Apple Container, Docker, and host runtimes

## 星数曲线

```mermaid
xychart-beta
    title "sero-labs/sero 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `85c3016f26ee` · [字段定义](../../DATASET.md)*
