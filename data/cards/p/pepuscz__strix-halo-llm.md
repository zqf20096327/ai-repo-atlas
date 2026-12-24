# pepuscz/strix-halo-llm

⭐ 42 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**BOSGAME M5 + OCuLink 双 7900 XTX 上六个本地大模型的固定配方与实测数据**

面向 BOSGAME M5（Ryzen AI Max+ 395，Radeon 8060S，128 GiB 统一内存）及外接 RX 7900 XTX 的本地 LLM 部署项目：提供六个模型（DeepSeek-V4.1-Flash、Mistral 5 Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next、DeepSeek-V4-Flash-0731 等）的固定版本 Ansible 配方，逐配置给出 decode/prefill 吞吐、困惑度与 30 项编码/数学质量检查结果。安装器校验硬件与权重产物、构建运行时并在本机端口启用 systemd 推理服务。限制：需特定 Ubuntu 版本与内核、数百 GB 磁盘，多数配置单次仅服务一个会话。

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

- 六个模型的可安装 Ansible 配方，STRIX_SYSTEM 变量选择配置
- 逐配置附实测 decode/prefill 速度与 30 项质量检查结果
- EXL3 量化方案支持最高 1M token 上下文输入
- 安装器校验硬件与产物后启用本机推理服务（127.0.0.1:18109）

## 适用场景

- 在 Strix Halo 硬件上按配方复现百万上下文本地模型部署
- 对比不同量化与硬件布局的本地推理吞吐数据
- 为外接 OCuLink GPU 的迷你主机搭建本地编码/数学模型服务

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L178: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 33 --> 43
    line [34, 35, 36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-25 34 → 2026-12-24 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `33df5d723d07` · [字段定义](../../DATASET.md)*
