# sahenjp/RapidTT

⭐ 3 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sahenjp/RapidTT) · 组织维护

**面向开发者的 Rust/C/汇编 LLM 推理运行时与 Tenstorrent 设备内核**

以 Rust、C11 与 x86-64 AVX2 汇编重写的 LLM 推理运行时，含主机计算库、采样/量化/KV 缓存等 54 个 C 导出函数、11 个汇编热路径内核，以及面向 Tenstorrent Blackhole P150A 的裸机 RISC-V/Tensix 设备内核与 HAL。Rust 工作区提供 BPE/Tiktoken 分词器、多模型解析器、OpenAI 与 Anthropic 兼容的 HTTP/SSE 服务端和 CLI。构建全程零 Python、零 C++。README 声明设备内核未在实体硬件上运行，服务端当前运行 CPU mock 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- x86-64 AVX2/FMA/F16C 汇编热路径内核与 C11 主机计算库（54 个 rapid_* 导出）
- Tenstorrent Blackhole P150A 的无 TT-Metal 依赖裸机 HAL 与 27 个设备内核单元
- OpenAI 与 Anthropic 兼容 HTTP/SSE 端点及 rapidtt CLI
- 构建零 Python、零 C++

## 适用场景

- 在支持 AVX2 的 Linux 主机上以 Rust 工具链运行 LLM 推理服务
- 为 Tenstorrent Blackhole 设备开发与交叉编译 Tensix 内核
- 通过 OpenAI/Anthropic 兼容端点接入自建推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LLM inference runtime, host compute library, and Tenstorrent Blackhole P150A device kernels rewritten in **Rust, C11
> L14: |`rust/`|Rust workspace (6 crates)|`rapidtt-sys` (FFI + CMake build), `rapidtt-core` (ops, NumPy-compatible PCG64 s
> L60: HTTP endpoints: `GET /health`, `GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/messages`.

## 星数曲线

```mermaid
xychart-beta
    title "sahenjp/RapidTT 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c2c82b68a79e` · [字段定义](../../DATASET.md)*
