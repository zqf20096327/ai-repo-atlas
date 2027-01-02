# antonellof/frink

⭐ 81 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/frink/) · 个人维护

**纯 Rust 编写的 GGUF 本地推理引擎，供开发者运行大模型**

以 Rust 实现加载器、内核、注意力与专家路由的 GGUF 推理引擎，覆盖 CPU、Apple Metal 与 CUDA 后端，不依赖 C/C++ 引擎。支持 120 种稠密与 MoE 架构、多种量化格式，提供 CLI 与兼容 OpenAI/Anthropic/Responses API 的服务器，含投机解码、连续批处理、前缀共享及 download/quantize/imatrix 等工具子命令。命令与参数与 llama.cpp 一致，并以逐 logit 对比校验一致性。预装二进制覆盖 macOS arm64 与 Linux x86_64，其他后端需自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120 种稠密与 MoE 架构，逐 logit 与参考实现对比验证
- 服务器提供 OpenAI/Anthropic/Responses API、工具调用、JSON schema、GBNF、嵌入与重排序
- 投机解码：draft 模型、MTP 头或无第二模型的 n-gram 方案
- 提供 frink-inference Rust 库供程序嵌入

## 适用场景

- 在 Mac（Metal）或本地 CPU/CUDA 机器上运行 GGUF 模型
- 部署 OpenAI 兼容的本地推理服务器供编码 agent 接入
- 量化模型并检查与参考实现的输出一致性

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: Frink runs GGUF language models from the command line or behind an
> L24: Commands and flags are the same as in llama.cpp, the reference it is
> L32: - **Server.** OpenAI, Anthropic and Responses APIs, tool calls, JSON

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 71 --> 82
    line [72, 73, 74, 75, 77, 78, 79, 80, 81, 81]
```

2026-12-04 72 → 2027-01-02 81（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `792dca33e25b` · [字段定义](../../DATASET.md)*
