# synchopate/llama-modchip

⭐ 1,457 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**在纯 CPU 上运行 26B-284B MoE 大模型的推理引擎**

基于 llama.cpp 的推理引擎发行版（v3.2.5），提供统一二进制，按系统 RAM（16/32/64 GB）与 CPU ISA（AVX-512/AVX2/NEON/Metal）自动选择预置 checkpoint，运行 Qwen3.8、DeepSeek-V4、Nemotron-3.5、Inkling-2-Mini 等 MoE 模型，宣称无需 GPU。机制包括 RouteCrack 2.0 投机解码、AVX-512 融合、Split-KV 解码与 HARP-Cache。通过 ./modchip 脚本完成安装、启动 llama-server（:8789）与 SSE 网关（:8787），支持终端聊天、Web HUD、基准测试与接入 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制自动检测 RAM 档位与 CPU ISA 并选型
- 支持 llama-server 与 :8787 SSE 网关的终端/Web 聊天
- 提供 bench、eval、perplexity、quantize 等工具
- 支持接入 Claude Code CLI 本地引擎

## 适用场景

- 在没有 GPU 的机器上本地运行大参数 MoE 模型
- 为本地代码 Agent 提供本地推理后端
- 对 CPU 推理性能做基准评测打分

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L29: One unified `llama-modchip v3.2.5` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L79: |**`./modchip start` / `stop`**|Starts or stops background `llama-server` (`:8789`) + Agentic SSE Gateway (`:8787`)

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 1595
    line [71, 375, 882, 938, 1095, 1187, 1231, 1263, 1320, 1342, 1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457]
```

2026-11-02 71 → 2026-12-04 1,457（+1,386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `471a57540a62` · [字段定义](../../DATASET.md)*
