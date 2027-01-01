# BrightRaider/universal-gpu-unlock

⭐ 261 · Rust · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**为 RTX 40/30/20 显卡开机解锁 Tensor 算力限制的工具**

一个 UEFI 预启动阶段运行的解锁工具：在 Windows 启动前解除 NVIDIA GeForce RTX 40/30/20 显卡上 FP16/BF16 矩阵运算降速到 FP32 的限制，支持 ACPI S3 睡眠后保持解锁（Ada/Ampere）、免 U 盘 ESP 自动启动、Secure Boot、多 GPU 与 Rust CLI，全部在内存运行、不刷写 VBIOS。面向同时玩游戏和跑本地 AI（PyTorch/CUDA/ComfyUI/WSL2）的 PC 用户，由 Windows 安装程序完成配置并在系统内验证速度。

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

- 预启动 UEFI 解锁，不刷写 VBIOS、无永久改动
- 支持 ACPI S3 睡眠后保持解锁（RTX 30/40）
- 免 U 盘 ESP 自动启动与 Rust CLI 安装程序
- 支持多 GPU、Intel/AMD 平台与无头（iGPU 显示）设置

## 适用场景

- 同一台 PC 上玩游戏并运行本地 AI 工作负载
- 在 ComfyUI/PyTorch 中缩短 FP16 图像生成与 LLM prefill 时间
- 通过 WSL2 在 Windows 下使用 CUDA 并保持解锁生效

## 场景标签

 · 领域:GPU/硬件工具

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L21: - **Made for Windows:** The unlock runs before any operating system. One small program sets everything up and tests

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 279
    line [72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151, 159, 172, 208, 232, 261]
```

2026-12-03 72 → 2027-01-01 261（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `60403a9ac0c5` · [字段定义](../../DATASET.md)*
