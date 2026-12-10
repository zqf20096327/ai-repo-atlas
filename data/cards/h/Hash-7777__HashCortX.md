# Hash-7777/HashCortX

⭐ 201 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先桌面 AI 工作台：多模型聊天与 agent 团队，数据不出机**

基于 Tauri v2 的原生桌面应用，将多提供商聊天、HashCoder 编码 agent、多 agent 协作画布、3D 建模（STL/OBJ/3MF/STEP）、ERP 生成与财务数据处理合并为七个工作区。RAG 知识库在本地完成索引与检索（bge-small-en-v1.5 经 ONNX Runtime 编译进应用），无后端、无遥测、无需账号，使用用户自备 API key。macOS 提供 DMG，Windows 提供安装包，构建未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 21 家云提供商、Ollama 及任意通用聊天格式本地模型应用接入
- RAG 完全本地运行：关键词索引与 384 维向量索引融合检索
- HashCoder 按模型规模分档（light mode/focused tools/full harness），每次编辑为可保留或撤销的 diff
- Agent Swarm 在画布上组建多模型 agent 团队并输出实时轨迹

## 适用场景

- 在本地离线环境用自带模型处理 PDF 与笔记问答
- 在自己的代码仓库里用带权限控制的编码 agent 改代码并跑测试
- 用自然语言描述生成可打印的 3D 零件或业务 ERP 应用
- 让多个模型组队协作完成建站等任务并逐步检查产出

## 场景标签

`多智能体` `编码 Agent` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L55:  Chats Every provider in one conversation, with projects, attachments, memory, a local knowledge base, a queue for 
> L56:  HashCoder A coding agent on your real project: file tree, diffs, terminal, Undo
> L89: HashCortx answers from your own files without sending them anywhere to be indexed. Retrieval-augmented generation (

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 168 --> 204
    line [171, 172, 173, 174, 179, 186, 188, 190, 197, 200, 201, 201]
```

2026-11-11 171 → 2026-12-10 201（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `59d89c0eee0d` · [字段定义](../../DATASET.md)*
