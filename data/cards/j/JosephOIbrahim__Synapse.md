# JosephOIbrahim/Synapse

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/JosephOIbrahim/Synapse) · 个人维护

**在 Houdini 内用自然语言生成并编辑节点的 AI 助手**

运行在 Houdini 22 面板中的 AI 助手：用户以自然语言描述任务，SYNAPSE 通过受控工具策略在场景中构建真实节点，结果可检查与编辑。支持本地或云端模型连接，检查每个模型选用的工具并拒绝不允许的操作（如 Python/VEX 执行、渲染、导出），提供本地认证密钥与多种停止控制。提供 Windows 安装包与源码安装两种方式，也支持外部 MCP 客户端（如 Claude Code）调用其工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成并编辑 Houdini 节点，每步工具调用经策略检查
- 支持 Ollama 本地模型及 Claude、Gemini、NVIDIA Nemotron、OpenAI 兼容端点
- 提供 138 个工具，HTTP /mcp 与 WebSocket /synapse 两条访问路径
- 多种停止机制：Stop、Cancel cook、Emergency halt 与自动轮次/token 限额

## 适用场景

- 在 Houdini 中用自然语言快速搭建节点网络
- 本地模型环境下离线驱动场景构建
- 通过 Claude Code 等外部客户端调用 SYNAPSE 工具
- 用 scene report 检查场景内容与损坏节点

## 场景标签

 · 领域:3D 制作工具/AI 助手

## 证据(README 行号)

> L3: # An AI assistant that runs inside Houdini 22.
> L5: Describe a task in plain words. SYNAPSE builds real nodes that you can inspect and edit.
> L106:     accDescr: You type a line. SYNAPSE reads it first. A request it knows, such as a scene report, it does itself,

## 星数曲线

```mermaid
xychart-beta
    title "JosephOIbrahim/Synapse 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8b1564283b96` · [字段定义](../../DATASET.md)*
