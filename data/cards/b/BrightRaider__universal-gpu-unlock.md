# BrightRaider/universal-gpu-unlock

⭐ 58 · C · GPL-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**一键解锁 RTX 40/30/20 系 Tensor Core 限速的 UEFI 预启动工具**

面向在消费级 GeForce 显卡上运行 AI 负载的用户，通过 UEFI 预启动阶段解除 NVIDIA 固件对 FP16/BF16 Tensor Core 矩阵吞吐的固件限制，不刷写 VBIOS。提供 Setup.bat 制作 USB 启动盘，UEFI 菜单支持易失性解锁、S3 睡眠持久化、NVRAM 无盘自启等模式；Windows 端提供 GUI Dashboard 与 CLI 基准校验脚本，支持英文/中文/德文界面。限制：GTX 16 系、USB4/雷电 eGPU 明确不支持，需关闭 CSM。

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

- UEFI 预启动解锁，0 次永久写入、无需刷 VBIOS
- 支持 ACPI S3 睡眠保持与 NVRAM 无 USB 自启
- 兼容 Secure Boot（可追加自签证书）与 Riot Vanguard 反作弊
- 提供 Windows GUI Dashboard 与 CLI 基准脚本（中/英/德界面）

## 适用场景

- 本地跑 FLUX/ComfyUI 出图前解除 Tensor Core 吞吐限制
- 同一台机玩游戏与跑 PyTorch 训练、需保持反作弊可用
- 通过 Check-GPU-Unlock.bat 验证 FP16/BF16 GEMM 吞吐

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L18: I built Universal GPU Unlock as a PC gamer who runs local AI workloads on the same machine. NVIDIA limits FP16/BF16

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 7 --> 62
    line [11, 12, 13, 14, 16, 18, 19, 22, 27, 31, 38, 41, 43, 51, 56, 58, 58]
```

2026-11-08 11 → 2026-11-29 58（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02be4865d176` · [字段定义](../../DATASET.md)*
