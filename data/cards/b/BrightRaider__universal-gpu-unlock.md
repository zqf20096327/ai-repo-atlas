# BrightRaider/universal-gpu-unlock

⭐ 92 · C · GPL-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**给 RTX 20/30/40 显卡解锁 Tensor Core FP16 累加限速的 UEFI 工具**

通过 UEFI 预启动修改解除消费级 GeForce 固件中的 FMLA32（FP16/BF16→FP32 累加）限速，覆盖 RTX 40/30/20 系列的约 60 个 PCI 设备 ID。提供 USB 启动菜单（标准解锁/S3 睡眠持久化/NVRAM 免 USB 自动解锁三种模式）、Windows 下的 Dashboard GUI 与 gpu-unlock.exe CLI 校验及基准测试，并附社区实测的 FP16 TFLOPS 数据表。无需刷 VBIOS，重启断电后非持久模式恢复原状；RTX 50 与 GTX 16 系列不支持。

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

- 免刷 VBIOS 的预启动解锁，支持 RAM-only 易失、S3 持久、NVRAM 免 USB 三种模式
- 支持 RTX 40/30/20 系列多型号、Intel/AMD 平台、多 GPU 与 Headless 计算
- Windows Dashboard 与 CLI 提供 verify 校验与 FMLA32/16 基准测试
- UEFI 菜单支持 EN/简体中文/DE 三语切换

## 适用场景

- 跑本地 AI 推理与 ComfyUI 出图时提升 FP16 Tensor 吞吐
- LoRA/SDXL 训练前解锁显卡的 FP32 累加限速
- 游戏与 AI 共用一台主机时保持解锁在睡眠唤醒后生效

## 场景标签

 · 领域:硬件固件工具/深度学习加速

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L18: I built Universal GPU Unlock as a PC gamer who runs local AI workloads on the same machine. NVIDIA limits **`FP16/B
> L44: ## Supported Hardware

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4 --> 96
    line [11, 12, 13, 14, 16, 18, 19, 22, 27, 31, 38, 41, 43, 51, 56, 58, 67, 72, 79, 84, 89, 89]
```

2026-11-08 11 → 2026-12-08 89（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5f30a7a1483a` · [字段定义](../../DATASET.md)*
