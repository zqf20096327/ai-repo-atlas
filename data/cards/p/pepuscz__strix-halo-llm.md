# pepuscz/strix-halo-llm

⭐ 42 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 Strix Halo 迷你主机上部署本地大模型的可复现 Ansible 配方与实测数据**

面向 BOSGAME M5（Ryzen AI Max+ 395，128 GiB 内存）及外接 RX 7900 XTX 的部署仓库：提供 DeepSeek、GLM、Mistral、Qwen 六个模型的固定版本 Ansible 安装配方，安装器校验硬件与工件后构建运行时并启用本地推理服务（127.0.0.1:18109/18111）。README 记录每种配置的 decode/prefill 速度、困惑度与 30 项质量检查结果，并注明仅支持单会话、需禁用 Secure Boot、按模型需 120–478 GB 磁盘。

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

- 六个模型的固定版本 Ansible 配方，安装器校验硬件与工件后启用本地推理服务
- 每个配置附 decode/prefill 实测速度、困惑度与质量检查（10 编码+20 数学任务）
- 支持 M5 单机、单卡与双 RX 7900 XTX（OCuLink）多种硬件组合
- EXL3 量化路径支持最长 1M token 输入

## 适用场景

- 在 Strix Halo 设备上按配方一键部署 DeepSeek/GLM 等本地大模型
- 参考实测数据选择适合自己硬件的量化方案与上下文长度
- 通过外接 GPU 扩展显存以运行 164–213 GB 的模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L155: Install one recipe at a time; `STRIX_SYSTEM` selects it from the table below.
> L180: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 34 --> 43
    line [35, 36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-27 35 → 2026-12-26 42（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7d1429afc7b3` · [字段定义](../../DATASET.md)*
