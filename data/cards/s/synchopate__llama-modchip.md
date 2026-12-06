# synchopate/llama-modchip

⭐ 1,464 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**让无 GPU 的 CPU 本地运行 26B-284B MoE 模型**

基于 llama.cpp 修改版的 CPU 推理引擎：统一二进制自动检测 CPU ISA（AVX-512/AVX2/ARM NEON/Apple Metal）、系统内存与模型家族，按 16/32/64GB RAM 档位加载对应 MaxQ 压缩检查点，运行 Qwen、DeepSeek-V4 284B、Nemotron-30B、Inkling-2-Mini 等 MoE 模型。包含 RouteCrack 2.0 投机解码、AVX-512 融合、量化 Split-KV 与 HARP-Cache 机制，并提供 ./modchip 脚本一键安装、本地 llama-server 与 SSE 网关、终端聊天、Web 面板、基准打分及接入 Claude Code CLI。面向希望本地 CPU 部署大模型、无 GPU 的开发者。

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

- 统一二进制自动检测 CPU ISA、RAM 档位与模型家族
- 按 16/32/64GB RAM 分档的 MaxQ 压缩检查点矩阵
- RouteCrack 2.0 投机解码与 AVX-512 融合 CPU 加速
- ./modchip 一键安装、聊天、Web 面板与基准打分

## 适用场景

- 在无 GPU 的 16-64GB 内存机器上本地运行大型 MoE 模型
- 将本地引擎接入 Claude Code CLI 进行编码任务
- 基准测试对比不同量化检查点的 CPU 吞吐

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L29: One unified `llama-modchip v3.3.0` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L82: |**`./modchip start` / `stop`**|Starts or stops background `llama-server` (`:8789`) + Agentic SSE Gateway (`:8787`)
> L86: |**`./modchip claude`**|Launches Claude Code CLI wired to the local engine with `/dev/shm` Slot-0 warm restore|

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 1603
    line [71, 375, 882, 938, 1095, 1187, 1231, 1263, 1320, 1342, 1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464]
```

2026-11-02 71 → 2026-12-06 1,464（+1,393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7a16b1354cbb` · [字段定义](../../DATASET.md)*
