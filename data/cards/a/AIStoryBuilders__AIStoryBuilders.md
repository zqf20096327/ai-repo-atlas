# AIStoryBuilders/AIStoryBuilders

⭐ 73 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/AIStoryBuilders/AIStoryBuilders) · [官网](https://aistorybuilders.com/) · 个人维护

**供小说作者使用的 AI 辅助写作应用（Windows 桌面与浏览器版）**

基于 .NET 11 的小说写作应用，提供 Windows MAUI 桌面版与 Blazor WebAssembly 浏览器版，共享同一套 Razor UI 与故事数据结构（时间线、地点、角色、章节）。用户接入自有 AI key 后可进行段落改写、Story Chat、知识库与写作声音配置；5.0 版新增配图、参考表、有声书与视频生成，全部依赖用户自己的 Google AI、OpenAI 或 ElevenLabs key。模型需通过能力探测（连接、工具调用、返回可解析 JSON）方可选用；嵌入向量始终在本地用 ONNX 运行。浏览器版数据存于 localStorage，容量有限且清空即丢失，需手动导出 .stybld 备份。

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

- Windows MAUI 与浏览器 WASM 双端，读写 V1 故事文件格式不变
- 模型接入前需通过能力探测（工具调用 + JSON 解析）
- 嵌入向量本地运行（ONNX all-MiniLM-L6-v2），不经云端
- 知识库（Markdown 页）与写作声音（词汇指纹 JSON）随故事导出

## 适用场景

- 管理和续写长篇小说的时间线、角色与章节
- 用自有 OpenAI/Google key 生成段落改写与配图
- 在无服务器环境用浏览器版写作并导出备份

## 场景标签

`AI 写作` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Write your next novel faster and easier.
> L155: JSON. Only verified models appear in the model lists. Embeddings always run locally (ONNX all-MiniLM-L6-v2), in
> L40: AI StoryBuilders V2 on **.NET 11** (release candidate): a **Windows MAUI Blazor Hybrid** app and a

## 星数曲线

```mermaid
xychart-beta
    title "AIStoryBuilders/AIStoryBuilders 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-21 73 → 2026-12-20 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a425ae0d5a5d` · [字段定义](../../DATASET.md)*
