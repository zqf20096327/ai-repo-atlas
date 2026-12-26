# oktin-labs/oktin

⭐ 18 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/oktin-labs/oktin) · [官网](https://oktin-labs.github.io/) · 组织维护

**Rust 编写的本地 LLM 推理运行时，直接加载 SafeTensors 并量化**

以 Rust 实现的本地 LLM 推理运行时：通过零拷贝 mmap 直接加载 Hugging Face SafeTensors（单文件与分片）及原生 .oktin 权重，加载时原地量化为 Q4_G64，可选用持久化磁盘缓存加速启动。支持 CPU（AVX-512 VNNI/AVX2+FMA/NEON）、CUDA GPU 及混合 CPU+GPU 层卸载，并提供 OpenAI/Anthropic 兼容的 HTTP 网关 oktin-edge。守护进程默认仅通过 0600 Unix 域套接字通信，不开放 TCP 端口。README 自行声明部分 GPU 后端（ROCm/Metal）尚未完成硬件基准验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 直接加载 SafeTensors 并原地 Q4_G64 量化，支持持久化 .oktin 缓存
- CPU/GPU/混合 CPU+GPU 层卸载，含 Q8 与 K8V4 KV 缓存选项
- OpenAI 与 Anthropic 兼容的 HTTP/SSE 网关 oktin-edge（带 Prometheus /metrics）
- 提供 oktin doctor 硬件预检、TUI 与 daemon/CLI

## 适用场景

- 在本地机器或 SBC 上直接加载 Hugging Face SafeTensors 权重做推理
- 在受限显存（如 4 GB VRAM）设备上通过量化与混合卸载运行模型
- 通过 OpenAI 兼容网关为本地模型暴露 HTTP API

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Oktin — Clean-Slate Local LLM Inference Runtime in Rust
> L7: Oktin loads standard Hugging Face `SafeTensors` (single-file and sharded) and native `.oktin` weights directly via z
> L5: LLM inference in Rust with minimal setup and minimal memory footprint.

## 星数曲线

```mermaid
xychart-beta
    title "oktin-labs/oktin 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 19
    line [3, 4, 18]
```

2026-12-23 3 → 2026-12-26 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `220357cd13d4` · [字段定义](../../DATASET.md)*
