# AIStoryBuilders/AIStoryBuilders

⭐ 73 · C# · MIT · 推送 2026-11-20 · [GitHub](https://github.com/AIStoryBuilders/AIStoryBuilders) · [官网](https://aistorybuilders.com/) · 个人维护

**面向小说作者的 AI 辅助写作应用（Windows/浏览器）**

基于 .NET 11 的小说写作应用，含 Windows MAUI 桌面版与 Blazor WebAssembly 浏览器版，共享一套 Razor 类库。围绕故事数据结构组织标题、时间线、地点、角色、章节等要素；V2 新增可选的 Markdown 知识库与写作声音（词汇指纹 JSON）。AI 模型须通过能力探测（连接、工具调用、可解析 JSON）方可选用；嵌入模型本地运行（ONNX all-MiniLM-L6-v2）。需 .NET SDK 11 与 maui-windows workload 从源码构建，仅支持 Windows 桌面目标。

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

- Windows MAUI 与浏览器 WASM 双形态，共享同一 UI 与逻辑
- AI 模型接入前须通过能力探测（连接、工具调用、JSON 解析）
- 嵌入向量本地运行（ONNX all-MiniLM-L6-v2）
- 兼容 V1 故事文件格式，支持 .stybld 导出

## 适用场景

- 管理小说的时间线、地点、角色与章节结构
- 让 AI 重写或续写段落并与 AI 讨论剧情
- 为故事维护 Markdown 知识库和写作风格指纹

## 场景标签

`AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L5: Write your next novel faster and easier.
> L16: A two-minute tour of 4.0: connect an AI provider, create a story, write with AI, Story Chat, the Knowledge Base and
> L144: JSON. Only verified models appear in the model lists. Embeddings always run locally (ONNX all-MiniLM-L6-v2), in

## 星数曲线

```mermaid
xychart-beta
    title "AIStoryBuilders/AIStoryBuilders 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 71 --> 74
    line [72, 73, 73]
```

2026-11-06 72 → 2026-12-06 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d8d99f48724e` · [字段定义](../../DATASET.md)*
