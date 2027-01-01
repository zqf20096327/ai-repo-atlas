# pepuscz/strix-halo-llm

⭐ 43 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 BOSGAME M5（可加双 RX 7900 XTX）上本地运行大模型的 Ansible 配方与实测数据集**

为 BOSGAME M5（Ryzen AI Max+ 395 / Radeon 8060S / 128 GiB RAM）以及可选的 OCuLink 外接 RX 7900 XTX 显卡提供六款大模型（DeepSeek-V4.1-Flash、Mistral 5 Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next 等）的可安装 Ansible 配方，附带 decode/prefill 速度与质量检查的实测结果表。安装脚本校验硬件与产物、构建推理运行时并启用本地推理服务（127.0.0.1:18109）。限制：主机需 Ubuntu 26.04 LTS、关闭 swap 与 Secure Boot，指定内核版本，每型号需 120–478 GB 磁盘。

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

- 六个模型的固定版本 Ansible 配方，按 STRIX_SYSTEM 变量选择
- 各硬件组合（M5 单机 / 单卡 / 双卡）的 decode/prefill 与质量实测表
- EXL3 等量化方案支持最长 1M token 上下文输入
- 安装器校验硬件与产物后构建运行时并注册 systemd 服务

## 适用场景

- 在 Strix Halo 平台上按配方部署长上下文本地大模型
- 对比不同量化方案在同一硬件上的速度与质量数据
- 为 OCuLink 外接双 RX 7900 XTX 的配置复现部署

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L180: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 
> L23: |Ansible recipe|recipe|

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 44
    line [36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-02 36 → 2027-01-01 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fc26bc0e7cc3` · [字段定义](../../DATASET.md)*
