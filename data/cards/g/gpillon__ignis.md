# gpillon/ignis

⭐ 87 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**面向 NVIDIA RTX 单卡、为编码 agent 负载设计的推理引擎**

用 Rust 与 C++/CUDA 实现的单卡推理引擎，专注在 RTX 显卡上服务 Qwen 系列模型（Qwen4-35B-A3B、Qwen3.8-27B/125B Flash-Next MoE、Qwen-Image-2.1-Turbo），负载形态围绕一个主 agent 加多个 subagent 并发访问同一张卡：最多 8 条常驻解码 lane、按字节预算的 paged KV cache、会话状态跨请求保持、无需解码 token 的 /v1/decide 决策端点。通过 OpenAI 兼容 API 提供流式补全与图像生成，内置 Playground、Monitor 与 Prometheus 指标。发布物为 Windows/Linux 二进制与容器镜像，需 RTX 30 系列起 12GB 以上显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API、Playground、Monitor 与 Prometheus 指标打包在单个二进制
- 服务器可在不重启的情况下切换已加载模型，空闲 5 分钟后卸载
- 支持结构化输出、严格工具调用、图像输入与无 token 解码的 /v1/decide 端点
- 发布物按计算能力 8.6 与 12.0 构建，覆盖 RTX 30/40/50 与 RTX PRO 6000

## 适用场景

- 在本机 RTX 显卡上为编码 agent 及其 subagent 提供 LLM 后端
- 通过 OpenAI 兼容 API 接入现有客户端做本地推理
- 在单卡上生成与编辑图像（Qwen-Image-2.1-Turbo）

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A single-GPU inference engine for Qwen4 (the 35B-A3B MoE), Qwen3.8 (the 27B and the 125B Flash-Next MoE) and Qwen-I
> L58: non-streaming completions over the OpenAI v1 API, and is shaped around the
> L66: metrics ship in the binary.

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 73 --> 88
    line [74, 75, 76, 79, 80, 81, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-29 74 → 2026-12-28 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a8a07cbfa485` · [字段定义](../../DATASET.md)*
