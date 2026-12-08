# synchopate/llama-modchip

⭐ 1,472 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**在纯 CPU 上运行 26B–284B MoE 大模型的本地推理引擎**

基于 llama.cpp（rebase 至上游提交）的 CPU 推理发行版，针对 16/24/32/64 GB 内存档位提供 MaxQ 量化检查点与统一二进制，自动检测 CPU ISA（AVX-512/AVX2/NEON/Metal）与内存档位，支持 RouteCrack 2.0 投机解码、SealKV、AVX-512 融合等功能。提供 modchip 脚本一键安装模型、启动 llama-server 与 SSE 网关、终端聊天、基准测试及接入 Claude Code CLI。覆盖 Linux/macOS/Windows，Linux 二进制静态链接、要求 GLIBC ≤ 2.30。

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

- 统一二进制自动检测内存档位与 CPU ISA（AVX-512/AVX2/ARM64 NEON/Metal）
- 按 16/32/64 GB 内存档位提供 MaxQ 压缩检查点与 preset 安装
- RouteCrack 2.0 投机解码与多档 CPU 速度基准数据（JSON 记录）
- modchip 命令行覆盖安装、服务启停、聊天、评测与 Claude Code 接入

## 适用场景

- 无 GPU 机器上本地运行大型 MoE 模型
- 按本机内存容量选择合适的量化模型档位
- 为 Claude Code CLI 接入本地推理引擎
- 对本地 CPU 推理做基准测试与调优

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L29: One unified `llama-modchip v3.4.0` binary (`GLIBC <= 2.30`, static `libstdc++` & `libgomp`, zero external OpenMP `.
> L46: git clone https://github.com/synchopate/llama-modchip.git
> L82: |**`./modchip start` / `stop`**|Starts or stops background `llama-server` (`:8789`) + Agentic SSE Gateway (`:8787`)

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 266 --> 1578
    line [375, 882, 938, 1095, 1187, 1231, 1263, 1320, 1342, 1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1469]
```

2026-11-08 375 → 2026-12-08 1,469（+1,094）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b617a42ffd6d` · [字段定义](../../DATASET.md)*
