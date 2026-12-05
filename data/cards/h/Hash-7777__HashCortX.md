# Hash-7777/HashCortX

⭐ 200 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Hash-7777/HashCortX) · [官网](https://hashcortx.com/) · 个人维护

**本地优先的多模型 AI 桌面工作台：聊天、编码代理与多代理**

基于 Tauri v2 的本地优先桌面应用，含七个工作区：多提供商聊天、编码代理 HashCoder、画布式 Agent Swarm、3D 零件生成、ERP 构建、财务数据处理与代码沙箱。模型通过用户自带密钥接入 21 家云提供商或 Ollama 等本地运行时；RAG 知识库用内嵌 bge-small-en-v1.5 模型在本机索引与检索；代理的每次文件改动以 diff 呈现并需用户批准，操作写入审计日志。macOS 提供 Apple Silicon 安装包，Windows 提供 10 安装包，MIT 许可。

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

- 21 家云提供商与 Ollama/本地模型并排接入，密钥由用户自持
- HashCoder 编码代理：diff 审批、测试验证、按模型规模分三档 harness
- 本地 RAG：bge-small-en-v1.5 经 ONNX Runtime 内嵌运行，关键词+语义混合检索
- macOS 系统沙箱、Rust 块名单、本地审计日志

## 适用场景

- 在本地机器上比较并排使用多家云与本地模型对话
- 让编码代理在真实项目上改代码并跑测试验证
- 对本地 PDF 与笔记做离线语义检索问答

## 场景标签

`聊天机器人` `编码 Agent` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: Chat, a coding agent, agent teams, a 3D CAD forge and an ERP builder,
> L32:  Every model, side by side Twenty-one cloud providers, Ollama, and any local model app that speaks the common chat 
> L104: - **Every passage is indexed twice:** by its keywords, and as a 384-number meaning vector made by `bge-small-en-v1

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashCortX 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 165 --> 203
    line [169, 168, 171, 172, 173, 174, 179, 186, 188, 190, 197, 200]
```

2026-11-02 169 → 2026-12-05 200（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `329bae27827f` · [字段定义](../../DATASET.md)*
