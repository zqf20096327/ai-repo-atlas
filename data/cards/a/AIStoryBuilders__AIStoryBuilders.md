# AIStoryBuilders/AIStoryBuilders

⭐ 73 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AIStoryBuilders/AIStoryBuilders) · [官网](https://aistorybuilders.com/) · 个人维护

**小说写作应用：用自备 LLM 密钥改写、续写并管理故事**

基于 .NET 11 的小说写作工具，提供 Windows MAUI 桌面版与无服务器 Blazor WebAssembly 浏览器版，共享一套 Razor UI。核心是段落编辑器与结构化故事数据（时间线、地点、角色、章节），可选 Knowledge Base 与写作声音（词法指纹）。AI 功能包括改写段落、Story Chat、分镜图片、有声书与视频生成，均需用户自备 Google AI、OpenAI 或 ElevenLabs 密钥。提供本地 MCP 服务器与 WebMCP 供 AI agent 操作全部功能；模型接入前须通过能力探测。嵌入模型本地运行（ONNX all-MiniLM-L6-v2）。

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

- Windows MAUI 与浏览器 WASM 双端应用，共享同一 Razor 类库
- AI 改写段落、Story Chat、图片/有声书/视频生成，使用用户自备密钥
- 本地 MCP 服务器与 WebMCP 让 agent 操作全部功能，花钱或删除前需确认
- 模型接入前执行能力探测（工具调用与 JSON 解析检查），嵌入模型本地 ONNX 运行

## 适用场景

- 用 AI 改写和续写小说章节并维护角色/时间线一致性
- 为故事生成配图、有声书与视频
- 从浏览器直接写作，故事保存在 localStorage 并可导出
- 让 AI agent 通过 MCP 代为操作写作应用的各项功能

## 场景标签

`AI 写作` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Write your next novel faster and easier.
> L35: All of it is optional and uses your own Google AI, OpenAI or ElevenLabs key. Without a key, none of it appears.
> L146: Both apps let an AI agent use every feature. It is off until you turn it on in **Settings**, and the app asks befo

## 星数曲线

```mermaid
xychart-beta
    title "AIStoryBuilders/AIStoryBuilders 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-23 73 → 2026-12-22 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `76089c727d1a` · [字段定义](../../DATASET.md)*
