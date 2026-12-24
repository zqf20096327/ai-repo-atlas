# Hash-7777/HashCortX

⭐ 214 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先的多模型 AI 桌面工作台：聊天、编码 agent、多智能体**

基于 Tauri v2 的原生桌面应用，把多供应商聊天、编码 agent（HashCoder）、agent 团队画布、3D CAD 生成、ERP 构建器与本地 RAG 知识库集成在一个应用内，不设后端、无遥测、无需账号，密钥由用户自持。HashCoder 以 harness 机制约束模型行为：读项目、按 diff 编辑、运行测试验证、复审并自我回退；按模型规模分 light/focused/full 三档适配。MIT 许可，提供 macOS（Apple Silicon）与 Windows 10 构建版。限制：大任务拆分功能默认关闭，官方标注尚未在真实运行中充分验证。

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

- 21 家云供应商加 Ollama 及任意兼容聊天格式的本地模型，用户自持密钥
- 本地 RAG：bge-small-en-v1.5 嵌入经 ONNX Runtime 内置于应用，索引检索全程本机
- HashCoder harness：diff 编辑、测试验证、reviewer 复审与自我回退循环
- 3D Forge 生成 STL/OBJ/3MF/STEP 模型；ERP agent 导出单文件 HTML 应用

## 适用场景

- 在一个桌面应用内对比使用多家云模型与本地模型
- 在自己的真实项目上让编码 agent 以 diff 与测试验证方式改代码
- 在断网环境下对本地 PDF 与笔记做语义检索问答
- 用 agent 团队画布协作完成网站等多文件任务

## 场景标签

`多智能体` `编码 Agent` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L7: Chat, a coding agent, agent teams, a 3D CAD forge and an ERP builder,
> L35:  Every model, side by side Twenty-one cloud providers, Ollama, and any local model app that speaks the common chat 
> L95: HashCortx answers from your own files without sending them anywhere to be indexed. Retrieval-augmented generation (

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 170 --> 218
    line [174, 179, 186, 188, 190, 197, 200, 201, 200, 201, 202, 207, 208, 214]
```

2026-11-25 174 → 2026-12-24 214（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ce0913eb3592` · [字段定义](../../DATASET.md)*
