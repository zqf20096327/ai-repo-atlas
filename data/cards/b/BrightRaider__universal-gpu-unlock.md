# BrightRaider/universal-gpu-unlock

⭐ 117 · C · GPL-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**为 RTX 20/30/40 显卡解锁 Tensor Core FP32 累加性能限制的 UEFI 工具**

预启动 UEFI 工具，通过修改固件层的 FMLA32 限制释放 GeForce 消费卡的 Tensor Core FP16/BF16→FP32 累加性能。以 USB 启动盘方式运行（Setup.bat 制作，F8/F11/F12 进入菜单），提供三种持久化模式：易失性 RAM 解锁、ACPI S3 跨睡眠保持、NVRAM 无盘自动解锁。附带 Windows CLI（gpu-unlock.exe verify）与 GUI Dashboard 做验证与基准测试。限制：仅支持 RTX 20/30/40 系列特定 PCI 设备 ID，RTX 50、GTX 16 系、USB4 eGPU 不支持，Turing 卡不支持 S3 睡眠保持且需启用 GSP。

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

- 三种解锁模式：RAM 易失解锁、S3 睡眠保持（Ada/Ampere）、NVRAM 无盘自动解锁
- 支持 PyTorch/CUDA/WSL2 环境下的 Tensor 性能提升
- 提供 Windows CLI 与 GUI Dashboard 进行验证、FMLA32/16 基准与功耗/频率调节
- 面向 RTX 40/30/20 全系列列出具体支持型号与 PCI 设备 ID

## 适用场景

- 在消费级 RTX 卡上运行 ComfyUI/SDXL 等本地 AI 负载时提升 Tensor 吞吐
- LoRA 训练等 FP16/BF16 计算场景解除固件性能限制
- 游戏与本地 AI 共用一台机器时保持系统兼容（Secure Boot、Vanguard、S3 睡眠）

## 场景标签

 · 领域:硬件/系统工具（GPU 固件层解锁）

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L18: I built Universal GPU Unlock as a PC gamer who runs local AI workloads on the same machine. NVIDIA limits **`FP16/B
> L46: ## Supported Hardware

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10 --> 126
    line [19, 22, 27, 31, 38, 41, 43, 51, 56, 58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117]
```

2026-11-18 19 → 2026-12-17 117（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `72473f639246` · [字段定义](../../DATASET.md)*
