# parth-thakre/exl3-rdna4-recipes

⭐ 24 · Shell · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**AMD RX 9070 XT 上运行 EXL3 量化模型的本地推理方案集**

面向在单张 AMD RX 9070 XT/9070（gfx1201, 16 GB）上运行量化 EXL3 大模型的 Linux 用户：封装上游 ExLlamaV3 并叠加 RDNA4 补丁，配合未修改的 TabbyAPI 提供 OpenAI 兼容本地服务。提供两个模型档案（Qwen3.8-27B 与 Inkling 2 Mini，含 DFlash2 草稿模型），附速度、上下文、显存占用等实测表格。安装途径为容器一行命令或宿主机脚本（需编译、ROCm HIP SDK、Python 3.12）；仅在一台机器上测试过，Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 ExLlamaV3 v1.6.9+1 并提供自维护的 RDNA4 补丁
- 两个模型档案：Qwen3.8-27B（96k-128k 上下文）与 Inkling 2 Mini（128k，含视觉）
- 容器一键安装脚本与宿主机安装脚本两种途径
- 附两份量化模型的质量基准数据（GPQA Diamond、KL 散度）

## 适用场景

- 在 RX 9070 XT 上本地部署代码与对话 LLM 服务给 coding agent 使用
- 需要 OpenAI 兼容 API 但无 NVIDIA 显卡时的推理后端
- 复现或改进 RDNA4 上 EXL3 推理的构建流程

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Run quantized EXL3 language models on one AMD RX 9070 XT or RX 9070 (`gfx1201`, 16 GB) under Linux as a local OpenAI
> L44: ## Quick start: container (any distro)
> L70: - **GPU.** AMD RX 9070 XT or RX 9070 (`gfx1201`, 16 GB). Only the 9070 XT has been tested.

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 14 --> 25
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-12-04 15 → 2026-12-20 24（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `84fad5891306` · [字段定义](../../DATASET.md)*
