# AIStoryBuilders/AIStoryBuilders

⭐ 73 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AIStoryBuilders/AIStoryBuilders) · [官网](https://aistorybuilders.com/) · 组织维护

**面向小说作者的 AI 辅助写作应用**

基于 .NET 11 的小说写作应用，提供 Windows MAUI 桌面版与浏览器 Blazor WebAssembly 版，共用一套 Razor 类库。核心功能包括段落编辑与 AI 改写、故事时间线/地点/人物结构化数据、可选知识库与写作风格指纹，5.0 加入插图、参考表、有声书与视频生成。AI 模型需通过能力探测（连接、工具调用、JSON 解析）方可使用；嵌入模型本地运行（ONNX all-MiniLM-L6-v2）。用户需自备 OpenAI/Google AI/ElevenLabs 等 API key；提供 MCP/WebMCP 供 AI agent 操作全部功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows MAUI 与浏览器 WASM 双端应用，共享同一故事文件格式
- AI agent 经本地 MCP 服务器或 WebMCP 可调用全部功能，花钱/删除前需确认
- 模型接入前需通过连接+工具调用+JSON 探测的能力检查
- 支持插图、有声书、视频生成，需自备 Google AI/OpenAI/ElevenLabs key

## 适用场景

- 用 AI 改写与续写功能加速小说写作
- 管理包含时间线、地点、人物的长篇故事结构
- 为故事生成插图、有声书与视频
- 让 AI agent 代为操作写作应用的全部功能

## 场景标签

`AI 写作` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Write your next novel faster and easier.
> L7: The V2 story workspace: the paragraph editor showing a section the AI rewrote
> L43: All of it is optional and uses your own Google AI, OpenAI or ElevenLabs key. Without a key, none of it appears.
> L174: JSON. Only verified models appear in the model lists. Embeddings always run locally (ONNX all-MiniLM-L6-v2), in

## 星数曲线

```mermaid
xychart-beta
    title "AIStoryBuilders/AIStoryBuilders 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-12-01 73 → 2026-12-30 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a959f8399246` · [字段定义](../../DATASET.md)*
