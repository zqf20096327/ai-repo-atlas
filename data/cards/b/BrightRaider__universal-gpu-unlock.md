# BrightRaider/universal-gpu-unlock

⭐ 84 · C · GPL-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**为 RTX 40/30/20 系显卡解锁 Tensor Core FP32 速率限制的 UEFI 前置工具**

通过 UEFI 预启动阶段写入寄存器，解除 NVIDIA GeForce 消费级显卡固件中 FP16/BF16→FP32 Tensor Core 累加（FMLA32）的速率限制，支持易失性解锁、跨 ACPI S3 睡眠持久化与写入 NVRAM 的无 U 盘自动解锁三种模式。提供 Windows 侧 GUI Dashboard（功耗滑条、SM 频率上限、S3 状态指示）与 CLI 基准检查脚本。依赖 BIOS CSM 关闭；RTX 50（Blackwell）、GTX 16 系与 USB4 外接显卡盒不支持。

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

- 三种解锁模式：RAM 易失性解锁、S3 睡眠持久化、NVRAM 无 U 盘自动解锁
- 不刷写 VBIOS（0 次永久写入），带 Boot-Loop 保护机制
- GUI Dashboard 支持英/中/德三语与 1-W 功耗上限调节
- 附 Secure Boot 密钥追加与 Riot Vanguard 兼容流程

## 适用场景

- 在消费级 RTX 显卡上跑本地 LLM/ComfyUI 时解除 FP32 累加限速
- 需要解锁在睡眠/冷启动后持续生效的日常使用机
- Secure Boot 与反作弊环境下的无 VBIOS 刷写解锁

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L18: I built Universal GPU Unlock as a PC gamer who runs local AI workloads on the same machine. NVIDIA limits **`FP16/B

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4 --> 91
    line [11, 12, 13, 14, 16, 18, 19, 22, 27, 31, 38, 41, 43, 51, 56, 58, 67, 72, 79, 84, 84]
```

2026-11-08 11 → 2026-12-06 84（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `647839fd9a81` · [字段定义](../../DATASET.md)*
