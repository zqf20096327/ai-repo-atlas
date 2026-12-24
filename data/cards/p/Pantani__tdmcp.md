# Pantani/tdmcp

⭐ 71 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Pantani/tdmcp) · [官网](https://pantani.xyz/tdmcp/) · 个人维护

**TouchDesigner 的 MCP 服务器：用自然语言让 AI 搭建节点网络**

面向 TouchDesigner 的 Model Context Protocol 服务器，由三部分组成：AI 助手（Claude Desktop/Claude Code/Codex/Cursor）、Node 编写的 MCP 服务器、运行在 TouchDesigner 内部的 bridge。内嵌 629 个算子与 68 个 Python 类的参考知识库，提供 514 个工具，通过创建→校验→预览循环让 AI 生成音频响应、粒子、生成艺术、反馈、3D 等节点网络并自查错误。支持 OSC/MIDI/DMX/NDI 外部 IO，可选接入 AI 图像/视频/音乐与创意 RAG（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 629 算子、68 Python 类的知识库供 AI 使用真实算子
- 514 个工具分三层，从一行生成器到原子级节点操作
- create → verify → preview 循环，AI 自查并预览生成结果
- 支持 OSC/MIDI/DMX/NDI 外部控制与控制面板预设

## 适用场景

- 让 Claude/Cursor 用一句话生成音频响应粒子系统等视觉网络
- 实时视觉演出中通过控制面板和 MIDI 映射调参
- 为 TouchDesigner 项目批量搭建并自动排布节点

## 场景标签

 · 领域:创意编程/实时视觉

## 证据(README 行号)

> L12: **tdmcp is a Model Context Protocol (MCP) server
> L62: 2. **The tdmcp server** — a small Node program that gives the AI a set of
> L64: 3. **The bridge** — a tiny piece that runs *inside* TouchDesigner so the server

## 星数曲线

```mermaid
xychart-beta
    title "Pantani/tdmcp 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-24"]
    y-axis "stars" 62 --> 71
    line [63, 64, 65, 66, 67, 69, 70, 70]
```

2026-11-25 63 → 2026-12-24 70（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f23034cefd73` · [字段定义](../../DATASET.md)*
