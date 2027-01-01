# Harry-2546/rtx-5090-p2p-pex88096-consumer-platform

⭐ 22 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Harry-2546/rtx-5090-p2p-pex88096-consumer-platform) · 个人维护

**消费级主板上 4×RTX 5090 P2P 推理机的完整工程记录**

在 ASUS Z6-A 消费级 Intel 平台上，通过 Broadcom PEX88096 PCIe 交换机搭建 4×RTX 5090（共 128 GB VRAM）本地 LLM 推理机的带日期工程日志。记录 BIOS MMIO 窗口限制的修复方案（关闭 Re-Size BAR、pci=nocrs、setpci 重编程 BAR1）、交换机 P2P 实测带宽，以及基于 vLLM 的多轮调优、基准数据与错误修正清单。面向想在消费平台复现多 GPU P2P 推理的硬件爱好者与工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4×RTX 5090 经 PEX88096 交换机实现 P2P，实测 28.6 GB/s 单向/56.5 双向
- BAR/MMIO 窗口限制的修复步骤与启动服务脚本记录
- vLLM 多版本调优的逐项 A/B 数据与生产运行记录（6 天约 15,400 请求）
- 包含自纠错记录：16 处错误测量及修正

## 适用场景

- 在消费级主板（非 AM5/EPYC/Threadripper）上搭建多 GPU 推理机
- 排查 5090 多卡不 POST 的 BAR/MMIO 问题
- 参考 vLLM 在 4 卡 5090 上的调优配置与基准方法

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A complete, dated engineering record of building a **4×RTX 5090 (128 GB VRAM) LLM inference rig** on an ASUS ROG STR
> L11: - Serving Qwen3.8-Flash-Next NVFP4 (QWEN-PEDIA r10) on vLLM TP4+EP: **116 steps/s vs the author's 106 baseline**, ~

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/rtx-5090-p2p-pex88096-consumer-platform 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 23
    line [10, 16, 19, 22, 22]
```

2026-12-26 10 → 2027-01-01 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f60c92bb5aec` · [字段定义](../../DATASET.md)*
