# AIStoryBuilders/AIStoryBuilders

⭐ 73 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AIStoryBuilders/AIStoryBuilders) · [官网](https://aistorybuilders.com/) · 个人维护

**给小说作者用的 AI 写作应用：改写、续写与故事管理**

基于 .NET/MAUI Blazor 的写作应用，提供 Windows 桌面版与浏览器版，功能覆盖段落编辑、AI 改写、Story Chat、Knowledge Base 与 Writing Voice（词汇指纹风格档案）。5.0 新增配图、参考表、有声书与视频生成，均需用户自备 API key（Google AI/OpenAI/ElevenLabs）。模型接入前须通过能力探测（连接、工具调用、可解析 JSON）。支持 MCP/WebMCP 供 AI agent 操作全部功能，故事文件与 V1 格式互通，MIT 许可。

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

- Windows MAUI 桌面版与 Blazor WASM 浏览器版共享同一 UI
- 模型须经能力探测（工具调用+JSON 解析）方可使用
- 本地 MCP 服务器与 WebMCP 让 agent 操作全部功能
- 配图、有声书、视频生成依赖用户自有 API key

## 适用场景

- 用 AI 改写和续写小说章节
- 为故事建立知识库与角色/地点参考表保持一致性
- 将故事导出为带媒体的有声书或视频

## 场景标签

`AI 写作` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Write your next novel faster and easier.
> L7: The V2 story workspace: the paragraph editor showing a section the AI rewrote
> L55: AI StoryBuilders V2 on **.NET 11** (release candidate): a **Windows MAUI Blazor Hybrid** app and a

## 星数曲线

```mermaid
xychart-beta
    title "AIStoryBuilders/AIStoryBuilders 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-12-04 73 → 2027-01-02 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `228ffc7f633d` · [字段定义](../../DATASET.md)*
