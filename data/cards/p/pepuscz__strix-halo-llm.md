# pepuscz/strix-halo-llm

⭐ 42 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 BOSGAME M5 + RX 7900 XTX 上部署运行 DeepSeek/GLM/Qwen 的 Ansible 配方集**

面向 BOSGAME M5（Ryzen AI Max+ 395，128 GiB 内存）及可选双 RX 7900 XTX 外接显卡的本地大模型部署仓库：提供 DeepSeek-V4.1-Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next、DeepSeek-V4-Flash 四个模型的 Ansible 安装配方，附各硬件组合下的 prefill/decode 速度与 30 项质量任务实测数据。安装器校验硬件与模型工件、构建运行时并启用本地推理服务（127.0.0.1:18109）。主机需 Ubuntu 26.04 LTS，模型权重需 120–457 GB 磁盘。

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

- 四个模型的钉版 Ansible 配方，一键安装并启动本地推理服务
- 五种 DeepSeek 量化（EXL3/GSQ-RCO/Maya 等）的实测速度、困惑度与质量对比
- 支持 1M 上下文输入与多路 256K 会话的配置档案
- GPU 降压/功耗墙调参参数与完整硬件清单

## 适用场景

- 在 Strix Halo 迷你主机上复现实测过的本地大模型部署
- 对比不同量化与外接显卡方案的长上下文吞吐
- 搭建单会话本地推理服务供客户端调用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for four models on a **BOSGAME M5 / Ryzen AI Max+ 395**, tw
> L127: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 33 --> 43
    line [34, 35, 36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-21 34 → 2026-12-20 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6aeacf0b8c60` · [字段定义](../../DATASET.md)*
