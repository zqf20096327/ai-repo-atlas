# antonellof/frink

⭐ 81 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/frink/) · 个人维护

**纯 Rust 的 GGUF 推理引擎，支持 CPU/Metal/CUDA 本地运行**

用 Rust 从加载器、内核到注意力与专家路由完整实现的 GGUF 推理引擎，可命令行运行模型或以 OpenAI/Anthropic/Responses 兼容 API 提供服务。支持 121 种稠密与 MoE 架构（对照参考实现做 logit 校验）、多种量化类型、投机解码、连续批处理与前缀共享；附带下载、量化、imatrix、切分与基准等工具，并提供 Rust 库 frink-inference。预编译包覆盖 macOS arm64 与 Linux x86_64，其他后端经 Cargo 按特性编译。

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

- 纯 Rust 实现的 GGUF 推理引擎，无 C/C++ 底层引擎
- 支持 K-quants、IQ、MXFP4、F16/BF16 量化，权重内存映射保持量化态
- 服务器提供 OpenAI/Anthropic/Responses API、工具调用、JSON schema/GBNF 输出、嵌入与重排
- 投机解码支持 draft 模型、DFlash/DSpark/EAGLE-3、MTP 头与 n-gram

## 适用场景

- 在本地 CPU/Mac/NVIDIA GPU 上运行 GGUF 模型
- 本地起 OpenAI 兼容服务给编码 agent 使用
- 批量量化与切分 GGUF 模型文件
- 在 Rust 程序中嵌入流式文本生成

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: Frink runs GGUF language models from the command line or behind an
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1d3f3b5427f8` · [字段定义](../../DATASET.md)*
