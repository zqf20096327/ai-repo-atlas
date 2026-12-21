# Ephemeral-AI-Lab/mayfly

⭐ 25 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Ephemeral-AI-Lab/mayfly) · [官网](https://may-fly.dev) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供独立终端 TUI 前端**

Mayfly 是面向 DeepSeek Harness（dsh）的独立终端前端，以双进程运行：原生 dsh Host 负责 Agents、模型、工具与会话，独立 TUI 通过官方 HTTP/WebSocket Client 连接，负责输入、主题、面板与终端渲染；关闭 TUI 后 Host 工作继续。TUI 支持会话浏览/恢复/分支、计划模式、模型与权限配置、插件管理、主题定制、文件导出与远程附着/分离。当前开发分支针对官方 Harness 0.2.3-alpha.3，部分能力受官方 alpha API 限制，项目不通过扩展 dsh 上游来补齐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双进程架构：独立 TUI 经官方 HTTP/WebSocket Client 连接 dsh Host，可分离运行
- 会话导航：浏览/恢复/分支/回退与侧边对话（/btw）及子 Agent 树浏览
- 渲染 Markdown 表格、Mermaid 围栏、工具卡片、文件 diff、审批与提问
- 跨进程锁的更新事务，含阶段化安装、验证、回滚与恢复标记

## 适用场景

- 在终端中通过 TUI 使用和管理 dsh Host 上的编码 Agent 会话
- 关闭终端后让 Host 上的 Agent 任务继续运行，之后再附着回来
- 按主题定制与 slash 命令管理工作流、模型与权限预设

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Mayfly is an independent terminal frontend for DeepSeek Harness. The product runs as two processes: a native dsh **
> L16: This development branch targets official Harness `0.2.3-alpha.3`. End-to-end verification drives the real Host and 

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/mayfly 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-07", "2026-12-21"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-22 23 → 2026-12-21 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01a9e5c3c898` · [字段定义](../../DATASET.md)*
