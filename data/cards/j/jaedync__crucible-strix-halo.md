# jaedync/crucible-strix-halo

⭐ 53 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · [官网](https://srv.jaedyn.me/strix-halo-engine-optimization/index.html) · 个人维护

**在 AMD Strix Halo 单机运行 Qwen3.8 的本地推理引擎**

面向单台 AMD Strix Halo（Ryzen AI Max+ 395, gfx1151）机器的推理引擎，运行 Qwen3.8-Flash-Next 的 EXL3 量化包（4.05/3.05/4.18 bpw），提供 OpenAI 兼容 API（流式、工具调用、图像输入），默认 4 个 262,144 token 会话，支持 YaRN 扩展至 524K。自带 C++20 ROCm/HIP 内核与精确投机解码，会话缓存落盘。一键安装脚本或源码编译，仅支持该单一 GPU 架构，README 声明为研究软件而非生产服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 C++20 ROCm/HIP 内核，提供 EXL3 三种量化包
- OpenAI 兼容 API：流式、工具调用、图像输入
- 内存+SSD 会话缓存，后续轮次只为新 token 计费
- 单命令安装与 ./crucible 统一管理（setup/服务/回滚更新）

## 适用场景

- 在 128GB 统一内存的 Strix Halo 上本地跑 262K 上下文模型
- 给本地编码 agent 提供 OpenAI 兼容的推理后端
- 在同一台机器上按需切换 4 会话/长会话布局

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An inference engine for one model on one machine: Qwen3.8-Flash-Next (EXL3) on AMD Strix Halo, a Ryzen AI Max+ 395
> L103: - An OpenAI-compatible API with streaming, tool calls and image input, up to 8 sessions.
> L116: This is research software for one GPU architecture. It is not a production service.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 57
    line [13, 14, 7, 19, 20, 21, 26, 32, 33, 34, 35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 53]
```

2026-11-01 13 → 2026-12-04 53（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `58ff7d71432b` · [字段定义](../../DATASET.md)*
