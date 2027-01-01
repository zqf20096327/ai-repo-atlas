# joel-todd/RustMesh

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/joel-todd/RustMesh) · 个人维护

**把多台 Windows/Linux/Mac 的 GPU 池化为本地 LLM 集群**

纯 Rust 单二进制工具，将闲置的多台异构机器 GPU 通过 mutual-TLS QUIC 组成加密集群，用张量级拆分运行超过单卡 VRAM 容量的模型。提供 OpenAI 兼容网关（127.0.0.1:11435）、内置 MCP server、90+ 端点编排 API 与原生 egui 桌面应用 Studio。机制上支持 ggml-rpc 多机拆分、CPU+GPU MoE 协同、 speculative drafting 与 KV 量化，README 同时列出 1 GbE 下 prefill 受限的瓶颈说明。面向自托管本地推理的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mutual-Ed25519 QUIC TLS 1.3 加密的多机张量池化，支持 Win/Linux/macOS 混合组网
- OpenAI 兼容网关 + 内置 MCP server（stdio 与 Streamable HTTP），带 VRAM 租约
- 纯 Rust 单二进制，无需 Python/Node，提供 SHA-256 校验的预编译二进制与 Docker 镜像
- 支持 ggml-rpc 多机拆分、q* CPU+GPU MoE 协同与多 GPU 并发服务，按 RTT/带宽自动选择

## 适用场景

- 把手头几台电脑的 GPU 合起来跑超过单卡显存的本地模型
- 给编码 Agent 提供本地 OpenAI 接口并允许其预约 GPU 显存
- 跨 Windows/Linux/Mac 组建加密的自托管推理集群

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Pool spare Windows, Linux, and Mac GPUs over encrypted QUIC to run models bigger than any single GPU.**
> L5: One pure-Rust binary (zero Python, zero Node): OpenAI-compatible gateway (`127.0.0.1:11435`), mutual-TLS QUIC tensor
> L88: - **Models larger than your VRAM (`rustmesh-core`):** Automatically chooses between cooperative multi-PC `ggml-rpc`

## 星数曲线

```mermaid
xychart-beta
    title "joel-todd/RustMesh 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-31 8 → 2027-01-01 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bf07b1ae7b59` · [字段定义](../../DATASET.md)*
