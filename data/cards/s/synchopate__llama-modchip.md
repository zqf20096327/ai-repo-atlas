# synchopate/llama-modchip

⭐ 1,475 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**给个人用户提供 MoE 大模型的 CPU 推理运行时与量化检查点**

基于 llama.cpp 修改的 CPU 推理引擎，针对 26B-284B MoE 模型提供量化检查点（MaxQ 预设）与推理加速改动（sparse-relu2、1-bit LM head、RouteCrack 2.0 投机解码等）。统一二进制自动检测 CPU ISA（AVX-512/AVX2/NEON/Metal）与系统 RAM（16/32/64 GB 档位）并匹配对应模型。通过 ./modchip 脚本完成下载、启动 llama-server 与 SSE 网关、终端聊天和 Web 界面，提供预编译 Linux x86_64 二进制与 git clone 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 16/32/64 GB RAM 档位组织的量化检查点矩阵与预设
- 自动检测 CPU ISA（AVX-512 VBMI/VNNI、AVX2、ARM64 NEON、Apple Metal）
- 预编译 Linux x86_64 二进制，静态链接 libstdc++/libgomp
- 内置 llama-server、SSE 网关、终端聊天与 Web 遥测界面

## 适用场景

- 在 16-64 GB 内存的 CPU 机器上本地运行 MoE 大模型
- 为不同 RAM 档位选择匹配的量化检查点预设
- 本地启动推理服务并通过终端或网页进行对话

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: ### Unified 16 GB · 24 GB · 32 GB · 64 GB MaxQ Inference Engine for `Qwen4-35B-A3B`, `GLM-5.3-Flash`, `Qwen3.8-Flash
> L29: One unified `llama-modchip v4.1.0` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L48: ./modchip setup                  # Auto-detects 16GB / 32GB / 64GB RAM + CPU ISA, verifies SHA-256, writes start_se

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1057 --> 1513
    line [1095, 1187, 1231, 1263, 1320, 1342, 1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1475]
```

2026-11-12 1,095 → 2026-12-11 1,475（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `827abd28573e` · [字段定义](../../DATASET.md)*
