# Aero-by-AI/demiurge

⭐ 104 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Aero-by-AI/demiurge) · 个人维护

**MCP 模型内部调试引擎：供 AI agent 检查与改写推理过程**

用 C++20 从零编写的推理与调试引擎，读取磁盘上的 Qwen4-35B GGUF 文件，通过 MCP 服务器向 AI agent 暴露四个工具：读取候选词、定位可疑注意力头与专家、将其摘除后重跑、用随机片段做对照。模型文件只读不写，改动以可插拔 circuit 形式进行，退出后权重逐位还原。支持 Linux 上的 AMD/Intel CPU，无需 GPU，提供会话记忆 circuit 等机制。状态标注 experimental。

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

- 通过 MCP 暴露 trace_read/trace_word/trace_test/trace_status 四个调试工具
- 注意力头与专家均有地址，可摘除后重跑并用随机片段对照验证
- circuit 以临时方式叠加权重，模型文件永不写入，退出后逐位还原
- CPU 推理直接读 SSD，无需 llama.cpp 与 gufo，已在 1 GB 内存环境运行

## 适用场景

- 让 AI agent 追查模型为何偏好某个输出词并自我证伪
- 在不改权重的前提下对模型做临时微调与行为抑制
- 低内存 CPU 环境下本地运行 35B 级 MoE 模型
- 把长对话压缩为记忆 circuit 以腾空上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: **Demiurge** gives it the tools to do that, over MCP, on a real 35B model:
> L39: Any agent that speaks MCP can use it. The server runs on the Linux machine that has the model. Compile the engine o
> L30: Underneath is an inference engine in C++, written from zero for the Qwen4 35B, whose sums give **the same bits** as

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `b1bf64e57462` · [字段定义](../../DATASET.md)*
