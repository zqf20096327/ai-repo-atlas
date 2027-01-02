# Aero-by-AI/demiurge

⭐ 123 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Aero-by-AI/demiurge) · 个人维护

**面向 AI agent 的 LLM 内部机制调试引擎：定位并测试注意力头与专家**

用 C++20 从零编写的推理与调试引擎，读取磁盘上的 Qwen4-35B-A3B GGUF 模型，通过 MCP 向 AI agent 提供四个工具：读取候选词、定位推动某一词的注意力头/专家、将其移除后重跑决策、用随机片段做对照检验。模型文件只读不改，可手动接入 Pulse Core 语言编写的电路。定位为 CPU 路径，无需 GPU、无依赖，模型直接从 SSD 读取，声明状态为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器提供 trace_read/trace_word/trace_test/trace_status 四个内省工具
- C++20 无依赖实现，与 gufo CPU 参考代码位级一致，无需 GPU
- 专家从 SSD 按需读取，声明曾以 1 GB 内存运行
- 对 gufo 与 llama.cpp 给出速度与一致性对比数据

## 适用场景

- 让 MCP 兼容的 agent 调查模型为何输出某个词
- 对 35B 级 MoE 模型做注意力头与专家级的移除实验
- 在无 GPU 的 CPU 机器上本地运行 Qwen4 35B

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Demiurge: an engine that runs, debugs and rewires a language model straight from the disk
> L25: **Demiurge** gives it the tools to do that, over MCP, on a real 35B model:
> L36: Underneath is an inference engine in C++, written from zero for the Qwen4 35B, whose sums give **the same bits** as

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/demiurge 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 112
    line [24, 79, 104, 104]
```

2026-12-30 24 → 2027-01-02 104（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `e217283b1d06` · [字段定义](../../DATASET.md)*
