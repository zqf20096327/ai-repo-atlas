# ChrisChen667788/Your-First-LLM-Studio

⭐ 82 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · 个人维护 · 中文 README

**面向 Apple Silicon 用户的本地优先 LLM 评测与管理工作台**

First LLM Studio 是运行在 Apple Silicon 上的本地优先 LLM 工作台，将本地 MLX 运行时与远程 API 目标统一到一个操作界面，提供 Agent 会话、模型对比、微调、基准评测、模型发现、运行时遥测与管理监控等路由功能。用户可对新模型做硬件适配估算、同提示对比、内建任务评测与回归复查；桌面版提供 DMG 打包与验签分发，运行时层统一对接 MLX、Ollama、llama.cpp、vLLM 等本地运行时，并支持 MCP 扩展与 OpenAI 兼容接口。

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

- 统一运行时契约对接 MLX、Ollama、llama.cpp、LocalAI、vLLM、SGLang
- 覆盖 Agent 会话、Compare 对比、Fine-tune 微调、Benchmark 评测、Retrieval 检索等路由
- 提供硬件适配提示与风险信号的模型发现/安装验证
- 桌面版提供 ZIP/DMG 打包、签名与公证分发

## 适用场景

- 在新模型与日常使用的基线模型之间做同任务对比后决定是否更换
- 用自己的文档和提示集跑评测并查看得分、延迟与吞吐
- 在 Mac 上本地微调并导出 LoRA 适配器
- 调试本地运行时并查看遥测与运行恢复

## 场景标签

`模型评测` `微调` `LLM 可观测性` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L56: First LLM Studio is a local-first LLM workbench for Apple Silicon. It brings local MLX runtimes, remote API targets
> L89: |`v1.2.1` Runtime Fabric|Implements one normalized runtime contract across MLX, Ollama, llama.cpp, LocalAI, vLLM, a

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-12-03", "2026-12-04"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-11-01 81 → 2026-12-04 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b4195d178dd5` · [字段定义](../../DATASET.md)*
