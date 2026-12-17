# Pantani/tdmcp

⭐ 70 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Pantani/tdmcp) · [官网](https://pantani.xyz/tdmcp/) · 个人维护

**给 TouchDesigner 用户的 MCP 服务器，用自然语言生成节点网络**

tdmcp 是面向 TouchDesigner 的 Model Context Protocol 服务器，由三部分组成：MCP 服务器（Node 程序，提供 514 个工具与内嵌的 629 个 operator、68 个 Python 类的知识库）、运行在 TouchDesigner 内部的 bridge（监听 9980 端口，实际创建/连接/检查/预览节点）以及用户的 AI 助手。工作流程为 create→verify→preview 循环，生成的网络自动排布为左到右布局。安装方式包括 Claude Desktop 的 .mcpb 一键扩展与 git clone 源码构建（Node 22+）。面向艺术家/音乐人与开发者两类读者提供文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 629 个 operator、68 个 Python 类的 TouchDesigner 参考知识库
- 514 个工具，含 create_feedback_network/create_audio_reactive 等一键生成器
- bridge 在 TouchDesigner 内真实创建节点并以缩略图预览，create→verify→preview 自检循环
- 支持 OSC/MIDI/DMX/NDI 外部 IO 与控制面板、预设

## 适用场景

- 用自然语言让 AI 搭建音频反应、生成艺术、粒子或反馈类节点网络
- 为视觉演出实时调节控制面板旋钮并映射到 MIDI/DMX 控制器
- 让 AI 检查并修复 TouchDesigner 网络中的错误

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: **tdmcp is a Model Context Protocol (MCP) server
> L28: - **Real execution** — a small **bridge** running inside TouchDesigner that
> L62: 2. **The tdmcp server** — a small Node program that gives the AI a set of

## 星数曲线

```mermaid
xychart-beta
    title "Pantani/tdmcp 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-17"]
    y-axis "stars" 61 --> 71
    line [62, 63, 64, 65, 66, 67, 69, 70, 70]
```

2026-11-18 62 → 2026-12-17 70（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `09e00fe33523` · [字段定义](../../DATASET.md)*
