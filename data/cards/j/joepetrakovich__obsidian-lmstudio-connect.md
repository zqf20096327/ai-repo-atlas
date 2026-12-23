# joepetrakovich/obsidian-lmstudio-connect

⭐ 28 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/joepetrakovich/obsidian-lmstudio-connect) · 个人维护

**Obsidian 插件：本地 LM Studio 私密离线对话笔记**

为 Obsidian 提供连接 LM Studio 实例的 AI 聊天界面，并围绕笔记库提供轻量只读 agent 工具集。聊天视图可通过命令面板或侧边栏打开，支持在对话中引用笔记文件，LLM 可感知当前打开的笔记；也可直接使用 LM Studio 中配置的 MCP 服务器，或通过 `lmsc` 代码块在笔记内嵌入提示词。要求 LM Studio 服务器开启 CORS，并建议模型上下文长度至少 64256 tokens。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供连接 LM Studio 的聊天界面，支持私密离线使用
- 对话中可引用笔记文件，LLM 可感知当前打开的笔记
- 可直接调用 LM Studio 中配置的 MCP 服务器
- 支持在笔记中用 `lmsc` 代码块嵌入提示词

## 适用场景

- 在不联网、不上传数据的前提下与自己的笔记对话
- 在 Obsidian 中调用本地 LLM 与 MCP 服务器工具
- 在笔记中固化提示词并内嵌查看模型回答

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: An Obsidian plugin that provides an AI chat interface to an LM Studio instance and a lightweight read-only agent ha
> L12: use LLMs with your notes privately and offline.

## 星数曲线

```mermaid
xychart-beta
    title "joepetrakovich/obsidian-lmstudio-connect 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-24 26 → 2026-12-23 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1ed3474eb6a4` · [字段定义](../../DATASET.md)*
