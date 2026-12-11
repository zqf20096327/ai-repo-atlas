# pepuscz/strix-halo-llm

⭐ 40 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 Strix Halo 迷你主机上部署本地大模型的 Ansible 配方与实测数据**

面向 BOSGAME M5（Ryzen AI Max+ 395，128 GiB 内存）及外接 RX 7900 XTX 显卡的本地 LLM 部署工程：提供 DeepSeek-V4.1-Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next、DeepSeek-V4-Flash-0731 四个模型的固定版本 Ansible 安装配方，附每秒 token 的 decode/prefill 实测表和 30 项质量检查结果。安装器校验硬件与模型文件、构建运行时并启用本地推理服务（127.0.0.1:18109）。要求 Ubuntu 26.04 LTS 与特定内核版本；模型文件需 120–457 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个模型的固定版本 Ansible 配方，支持 M5 单机与 1–2 张外接 RX 7900 XTX 配置
- EXL3 量化支持最高 1M token 输入上下文
- 逐硬件配置的 decode/prefill 速度与 30 项编码/数学质量检查实测数据
- 安装器校验硬件与文件后构建运行时并启用本地推理服务

## 适用场景

- 在同一台 Strix Halo 设备上复现这些本地大模型部署
- 用 Ansible 一键切换不同模型与量化方案
- 参考实测数据选择适合自己硬件的量化配置

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for four models on a **BOSGAME M5 / Ryzen AI Max+ 395**, tw
> L106: Install one recipe at a time; `STRIX_SYSTEM` selects it from the table below.
> L127: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28 --> 41
    line [29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-12 29 → 2026-12-11 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ed991b9659c5` · [字段定义](../../DATASET.md)*
