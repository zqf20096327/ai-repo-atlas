# synchopate/llama-modchip

⭐ 1,457 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**零 GPU CPU 推理引擎：在 16-64GB 内存运行大型 MoE 模型**

基于 llama.cpp 重打包的统一 CPU 推理引擎，提供单一二进制自动探测 CPU ISA（AVX-512/AVX2/ARM NEON/Metal）、系统内存与模型家族，按 16/32/64 GB 三档 RAM 矩阵推荐对应量化检查点；集成 RouteCrack 2.0、AVX-512 Fusion、Split-KV 解码与 HARP-Cache。通过 ./modchip 脚本一键安装模型并启动本地服务（SSE 网关），支持终端聊天、Web HUD、基准测试及将 Claude Code 接入本地引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制自动探测 RAM 档位与 CPU 指令集
- 0 GPU 纯 CPU 推理 26B-284B MoE 模型
- ./modchip 一键安装、启动服务、聊天与评测
- 可将本地引擎接入 Claude Code CLI

## 适用场景

- 无 GPU 的 16-64GB 内存机器上本地运行 MoE 大模型
- 把 Claude Code 等 CLI 接到本地引擎上使用
- 对 CPU 推理性能做基准测试与打分

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L29: One unified `llama-modchip v3.2.2` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L44: git clone https://github.com/synchopate/llama-modchip.git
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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `603c3cbc1502` · [字段定义](../../DATASET.md)*
