# Pantani/tdmcp

⭐ 69 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Pantani/tdmcp) · [官网](https://pantani.xyz/tdmcp/) · 个人维护

**让 Claude/Cursor 等助手用自然语言搭建 TouchDesigner 节点网络的 MCP server**

一个面向 TouchDesigner 的 Model Context Protocol 服务器：用户向 MCP 兼容的 AI 助手（Claude Desktop、Claude Code、Codex、Cursor）描述视觉效果，AI 通过内嵌的 629 个操作符与 68 个 Python 类参考知识库生成节点网络，经 create→verify→preview 循环自检并返回预览图。提供 509 个工具，覆盖音频响应、生成艺术、粒子、3D、反馈等系统，支持 OSC/MIDI/DMX/NDI 外部控制；通过运行在 TouchDesigner 内的 bridge（端口 9980）实际驱动节点创建，bridge 可执行任意 Python，需注意网络安全配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 629 个操作符、68 个 Python 类的 TouchDesigner 知识库
- create→verify→preview 循环，AI 自检并预览生成的网络
- 509 个工具，含 OSC/MIDI/DMX/NDI 外部 IO 与控制面板生成
- 可选本地 Creative RAG（Ollama）供 AI 检索灵感素材

## 适用场景

- 用自然语言生成音频响应、粒子、反馈隧道等实时视觉网络
- 艺术家无需手写节点即可快速搭建可玩的可视化系统
- 开发者通过 CLI 与 REST API 自动化 TouchDesigner 工程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **tdmcp is a Model Context Protocol (MCP) server
> L60: 2. **The tdmcp server** — a small Node program that gives the AI a set of

## 星数曲线

```mermaid
xychart-beta
    title "Pantani/tdmcp 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 53 --> 70
    line [54, 62, 63, 64, 65, 66, 67, 69, 69]
```

2026-11-06 54 → 2026-12-06 69（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4e665efb96da` · [字段定义](../../DATASET.md)*
