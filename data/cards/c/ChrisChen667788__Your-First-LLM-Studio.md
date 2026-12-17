# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · 个人维护 · 中文 README

**Apple Silicon 本地优先 LLM 工作台：对比/微调/评测/遥测**

面向 Apple Silicon 的本地优先 LLM 工作台，把本地 MLX 运行时与远程 API 目标接入统一操作面：Agent 会话、Compare 对比、Fine-tune、Benchmark 评测、模型发现、检索知识管理、运行时恢复与管理监控。通过归一化运行时契约对接 MLX/Ollama/llama.cpp/LocalAI/vLLM/SGLang，提供 OpenAI 兼容 /v1 接口与 MCP 扩展注册。提供 ZIP/DMG 桌面打包（arm64），分发/生产晋升在 README 中保持 HOLD/BLOCKED 门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 归一化运行时契约覆盖 MLX、Ollama、llama.cpp、LocalAI、vLLM、SGLang
- /compare 用同一 prompt 对比基线与候选模型并交接给 Benchmark
- /fine-tune 提供数据集、训练、adapter 导出与 LoRA 运行证据
- v1.1 起提供自带 Node 的 Apple Silicon 桌面应用（ZIP/DMG、签名与公证）

## 适用场景

- 在本人工作负载上对比新模型与现有基线再决定是否更换
- 准备与验证 LoRA adapter 并留存可复查的评测证据
- 本地与远程模型目标收拢在一个工作台内统一调试运行时

## 场景标签

`微调` `模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L56: First LLM Studio is a local-first LLM workbench for Apple Silicon. It brings local MLX runtimes, remote API targets
> L91: |`v1.2.1` Runtime Fabric|Implements one normalized runtime contract across MLX, Ollama, llama.cpp, LocalAI, vLLM, a
> L87: |`v1.1.0-rc.1` Desktop Onboarding|Adds a self-contained Apple Silicon app with bundled Node, ZIP/DMG packaging, fir

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 78 --> 83
    line [81, 82, 81, 79, 79]
```

2026-11-18 81 → 2026-12-17 79（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a5c5a1ca5d42` · [字段定义](../../DATASET.md)*
