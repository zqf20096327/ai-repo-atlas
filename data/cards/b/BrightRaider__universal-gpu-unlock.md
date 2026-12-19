# BrightRaider/universal-gpu-unlock

⭐ 125 · C · GPL-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**RTX 20/30/40 显卡的 UEFI 开机前 Tensor 速率解锁工具**

在操作系统启动前通过 UEFI 阶段运行的工具，解除 NVIDIA GeForce RTX 40/30/20 系列上 FP16/BF16 混合精度矩阵运算的限制，不刷写 VBIOS、只驻留内存，关机后恢复原厂状态。提供 Setup.bat 制作 USB/ESP 自动启动、ACPI S3 睡眠后保持解锁（RTX 30/40）、多 GPU 与 Windows 侧 Dashboard/检查脚本（需 64 位 Python 3.10–3.13）。作者声明为个人项目，使用风险自负。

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

- 开机前 UEFI 解锁，RAM-only 不写 VBIOS，关机即恢复原厂
- 支持 Windows S3 睡眠后保持解锁（Ada/Ampere）
- ESP 自动启动（免 USB）与 Secure Boot 密钥添加方案
- Rust CLI 与 Windows Dashboard 提供速度测试与功耗/频率上限查看

## 适用场景

- 同一台电脑兼顾游戏与本地 AI 生图/推理的玩家
- 用 ComfyUI/FLUX 等工具跑本地图像生成时提升混合精度吞吐
- RTX 20/30/40 设备上运行本地 LLM 前解除矩阵运算限制

## 场景标签

 · 领域:硬件工具/AI 基础设施

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L129: - **Good to know:** This is my private project. You use it at your own risk.

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 134
    line [27, 31, 38, 41, 43, 51, 56, 58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125]
```

2026-11-20 27 → 2026-12-19 125（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `98885a4860cb` · [字段定义](../../DATASET.md)*
