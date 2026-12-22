# BrightRaider/universal-gpu-unlock

⭐ 136 · C · GPL-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护

**RTX 20/30/40 显卡开机前解锁 AI 张量算力的 UEFI 工具**

在操作系统启动前运行的 UEFI 解锁工具，针对 NVIDIA GeForce RTX 40/30/20（Ada/Ampere/Turing）恢复被限制的 FP16/BF16 混合精度矩阵运算速度，仅驻留内存、不写 VBIOS、重启后恢复出厂状态。通过 Setup.bat 制作 USB 或安装 ESP 自动引导，支持 ACPI S3 睡眠保持解锁（RTX 30/40）、Secure Boot 密钥追加、多 GPU、Rust CLI 与 Python Dashboard 测速。作者自述为私人项目，使用者自担风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAM-only 方式运行，0 次 VBIOS 写入，关机后恢复原厂状态
- 支持 Windows 睡眠（S3）后保持解锁（RTX 30/40），RTX 20 经休眠实现
- 免 USB 的 ESP 自动引导安装与 Secure Boot 密钥追加方案
- 附 Python Dashboard 实时测速与 Check-GPU-Unlock.bat 快速校验

## 适用场景

- 用同一台游戏 PC 跑本地 AI（ComfyUI、LLM 推理）并恢复受限的算力
- 不想刷 VBIOS 或永久改动显卡的情况下提升 FP16/BF16 吞吐
- 多 GPU 或无头工作站上批量解锁多张 GeForce 卡

## 场景标签

 · 领域:硬件工具/本地 AI 基础设施

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 145
    line [41, 43, 51, 56, 58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136]
```

2026-11-23 41 → 2026-12-22 136（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d408bf3ac06c` · [字段定义](../../DATASET.md)*
