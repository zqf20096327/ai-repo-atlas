# xarillian/chorus-llm

⭐ 22 · C++ · MIT · 推送 2026-12-07 · [GitHub](https://github.com/xarillian/chorus-llm) · 个人维护

**面向多 agent 应用的嵌入式本地 LLM 推理运行时**

基于 llama.cpp 构建的可嵌入式 LLM 运行时，面向原生应用、模拟与游戏：单个加载模型通过共享多序列上下文服务多个独立调度的 agent，提供持续批处理、优先级调度、持久会话状态、JSON Schema/GBNF 结构化输出与文本嵌入。以 C++ API 与稳定 C ABI 链接进宿主进程，也可进程外托管实现故障隔离；Godot 4.4+ 为首个引擎集成。无 CUDA、Python、云服务或独立推理服务器。从源码用 SCons/CMake 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单模型并发服务多 agent，共享上下文的持续批处理与优先级调度
- C++ API 与稳定 C ABI，可进程内嵌入或进程外托管
- Linux/Windows Vulkan 与 Apple Silicon Metal 加速，消费级 GPU 为一等目标
- JSON Schema/GBNF 结构化输出、逐请求生成参数与文本嵌入

## 适用场景

- 游戏 NPC 由本地 LLM 驱动多角色对话
- 模拟/多 agent 应用在进程内直接生成文本
- 为应用生成嵌入向量做本地相似检索

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Chorus** is a high-performance embeddable LLM runtime for native applications, simulations, and games.
> L7: Chorus is built for interactive workloads where one model serves many independently scheduled agents. It runs local 
> L9: The current local provider is built on `llama.cpp`, with Vulkan on Linux and Windows and Metal on Apple Silicon. Cho

## 星数曲线

```mermaid
xychart-beta
    title "xarillian/chorus-llm 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dabeaf877a66` · [字段定义](../../DATASET.md)*
