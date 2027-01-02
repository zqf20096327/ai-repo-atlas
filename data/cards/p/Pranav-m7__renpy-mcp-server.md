# Pranav-m7/renpy-mcp-server

⭐ 3 · Python · 推送 2026-12-27 · [GitHub](https://github.com/Pranav-m7/renpy-mcp-server) · 个人维护

**连接 AI 编码助手与 Ren'Py SDK 的 MCP 服务器**

基于 FastMCP 构建的 Model Context Protocol 服务器，将 Claude Desktop、Cursor、Antigravity、VS Code 等 AI 助手接入 Ren'Py SDK。提供 SDK 自动发现、脚本读写与备份、lint/compile/翻译/HTML5 构建等原生工具、Mermaid 故事流程图、素材审计与占位图生成、节奏分析等功能。通过 uvx 一键配置，也可本地 clone 运行；内置路径沙箱、自动备份与子进程安全机制。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 Ren'Py SDK，提供 doctor 健康检查
- 原生 SDK 工具：lint、compile、launch_game、generate_translations、build_web
- 故事流程图（Mermaid/JSON）与节奏、素材审计
- 路径沙箱与每次编辑的时间戳自动备份

## 适用场景

- 让 AI 助手自动检查并修复 Ren'Py 项目的 lint 错误
- 生成剧情分支流程图并发现死路与不可达标签
- 批量审计缺失素材并生成占位背景与立绘
- 为 Ren'Py 项目生成翻译并检查未翻译条目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Ren'Py MCP Server** is a free, open-source, plug-and-play **Model Context Protocol (MCP)** server built with **Fas
> L29: |**Native Ren'Py SDK Tools**|Run official `lint_project`, `compile_project`, non-blocking `launch_game`, `generate_

## 星数曲线

```mermaid
xychart-beta
    title "Pranav-m7/renpy-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `40e6952984fd` · [字段定义](../../DATASET.md)*
