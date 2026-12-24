# pepuscz/strix-halo-llm

⭐ 42 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 BOSGAME M5 迷你主机上运行大上下文本地 LLM 的 Ansible 配方与实测数据**

面向 BOSGAME M5（Ryzen AI Max+ 395，128 GiB 内存，Radeon 8060S）及外接 RX 7900 XTX 显卡的本地 LLM 部署仓库：提供 DeepSeek-V4.1-Flash、Mistral 5 Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next 等 6 个模型在 EXL3/GGUF 量化下的 Ansible 安装配方，并记录各硬件组合下的 decode/prefill 速度与 30 项质量检查结果。安装器校验硬件与产物后构建运行时，以 systemd 服务在 127.0.0.1 暴露推理端口。要求 Ubuntu 26.04、关闭 Secure Boot 与 swap，单个配方最多需约 478 GB 磁盘。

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

- 6 个模型的固定版本 Ansible 配方，按 STRIX_SYSTEM 变量选择
- 各模型在 M5/单卡/双卡配置下的 decode/prefill 实测 token 速率表
- EXL3 量化最高支持 1M token 输入上下文
- 安装器校验硬件与产物并启用本地推理 systemd 服务

## 适用场景

- 在 Strix Halo 平台上一键部署带 1M 上下文的本地大模型
- 在 M5 基础上通过 OCuLink 外接显卡扩展推理性能
- 参考实测数据选择适合自身硬件的量化方案

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L180: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `49b681abe55b` · [字段定义](../../DATASET.md)*
