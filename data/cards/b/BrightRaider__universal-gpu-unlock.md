# BrightRaider/universal-gpu-unlock

⭐ 232 · C · GPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**RTX 20/30/40 显卡 Tensor Core 解锁的 UEFI 预启动工具**

在操作系统启动前运行的 UEFI 解锁工具，针对 NVIDIA GeForce RTX 40/30/20 系列显卡，解除 FP16/BF16 矩阵运算的降速限制。不刷写 VBIOS、不永久改动显卡，通过 Windows 设置程序安装，支持免 U 盘自动引导、ACPI S3 睡眠后保持解锁（RTX 30/40）、Secure Boot、多 GPU 与 Rust CLI。仅支持纯 UEFI 模式，不支持 RTX 50/GTX 16xx 与外接 eGPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预启动 UEFI 解锁，无需 VBIOS 刷写与 U 盘，无永久改动
- 支持 ACPI S3 睡眠唤醒后保持解锁（RTX 30/40）
- 覆盖 RTX 20/30/40 系列，含移动版与多 GPU
- 附 Windows 设置程序与 Dashboard，含速度测试与状态显示

## 适用场景

- 让消费级 RTX 显卡跑本地 AI（ComfyUI、LLM 推理）时启用完整 FP16/BF16 速度
- 同一台电脑兼顾游戏与本地 AI 工作负载
- 多 GPU 或无头（iGPU 显示）配置下批量部署解锁

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L50: |Generation|Architecture|Supported Models|Windows Sleep (S3)|

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 51 --> 248
    line [67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151, 159, 172, 208, 232]
```

2026-12-02 67 → 2026-12-31 232（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f6cc8a346997` · [字段定义](../../DATASET.md)*
