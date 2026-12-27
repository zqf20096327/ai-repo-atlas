# pepuscz/strix-halo-llm

⭐ 42 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**为 Strix Halo 硬件提供六个大模型的 Ansible 部署配方与实测数据**

针对 BOSGAME M5（Ryzen AI Max+ 395）可选加装双 RX 7900 XTX 的硬件组合，提供 DeepSeek-V4.1-Flash、Mistral 5 Flash、GLM-5.3-Flash、Qwen3.8-Flash-Next、DeepSeek-V4-Flash 六个模型的固定版本 Ansible 部署配方，覆盖 EXL3、llama.cpp Vulkan、ROCm 等栈，附带 decode/prefill 速度与质量实测表格。安装脚本校验硬件与产物、构建运行时并启用本地推理服务（127.0.0.1）。主机需 Ubuntu 26.04 LTS 及指定内核版本，磁盘占用约 120–478 GB。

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

- 六个模型的 pinned Ansible 配方，按硬件组合区分（M5 单机/单卡/双卡）
- 附带实测 decode/prefill 速度、困惑度与 30 项质量任务结果
- 安装脚本校验硬件与产物，构建运行时并注册 systemd 推理服务
- EXL3 量化支持最高 1M token 输入

## 适用场景

- 在 Strix Halo APU 上部署可本地运行的大模型推理服务
- 按预算与显存组合选择模型量化方案时参考实测数据
- 用 Ansible 复现固定版本的本地 LLM 部署环境

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L180: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 
> L158: git clone https://github.com/pepuscz/strix-halo-llm.git

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-27"]
    y-axis "stars" 34 --> 43
    line [35, 36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-28 35 → 2026-12-27 42（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7dda768156f5` · [字段定义](../../DATASET.md)*
