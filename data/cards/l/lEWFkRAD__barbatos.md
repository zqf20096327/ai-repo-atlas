# lEWFkRAD/barbatos

⭐ 3 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lEWFkRAD/barbatos) · 个人维护

**单张 Blackwell GPU 上双 MoE 模型共驻推理引擎**

Rust + CUDA 13.0（sm_120a）实现的单进程单 GPU 推理引擎，在一张 RTX PRO 6000 Blackwell（96 GiB）上同时共驻 Inkling 2 Mini 与 Qwen4-35B-A3B 两个 MoE 模型。机制包括：EVOI 最优停机调用第二个模型、跨分词器 UTF-8 Byte-Trie KL 重心解码、内环 TIR（python_calc/ctx_grep 等工具）、DFlash2 推测解码、Paged CoW KV 缓存与零重启 RSI 专家覆盖。通过 OpenAI 兼容 HTTP/SSE 服务对外提供，附基准评测数据。限制：依赖特定 NVIDIA Blackwell 硬件（sm_120a）与 Rust/CUDA 工具链编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 同时共驻两个全上下文 MoE 模型，无模型交换
- OpenAI 兼容 API 服务（/v1/chat/completions 等）
- 内环 TIR 工具调用与 DFlash2 推测解码
- EVOI 最优停机 + 跨分词器 KL 重心联合解码

## 适用场景

- 在 Blackwell GPU 上本地推理 Qwen4-35B-A3B 与 Inkling 2 Mini
- 通过 OpenAI 兼容 API 接入自有应用的数学/代码生成
- 需要带 TIR 工具调用的本地推理链场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **Barbatos (`ASW-G-08`)** is a ground-up **Rust + CUDA 13.0 (`sm_120a`)** single-process, single-GPU **Twin-Reactor
> L92: |`crates/barbatos-server`|OpenAI-compatible Axum HTTP/SSE server (`/v1/chat/completions`, `/v1/models`, `/v1/health

## 星数曲线

```mermaid
xychart-beta
    title "lEWFkRAD/barbatos 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `5d5a4d195513` · [字段定义](../../DATASET.md)*
