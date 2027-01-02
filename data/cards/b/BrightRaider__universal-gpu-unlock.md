# BrightRaider/universal-gpu-unlock

⭐ 261 · Rust · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**UEFI 预启动解锁 NVIDIA RTX 20/30/40 的 FP16/BF16 算力限制**

在操作系统启动前运行的 UEFI 解锁工具，面向 NVIDIA GeForce RTX 40 (Ada)、RTX 30 (Ampere) 与 RTX 20 (Turing) 显卡。通过 Windows 程序下载文件并配置 ESP 引导或 USB 启动盘完成解锁，RAM-only 方式运行、不做 VBIOS 刷写、不修改显卡。支持 Windows 睡眠（S3，RTX 30/40）、免 U 盘自动启动、Secure Boot、多 GPU，附带 Rust CLI 与速度测试/Dashboard；Windows 侧 Dashboard 需要 64-bit Python 3.10–3.13（可选）。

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

- 预启动 UEFI 解锁，不刷 VBIOS、无永久改动
- ACPI S3 睡眠后保持解锁（RTX 30/40，单卡与多卡）
- stickless ESP 自动启动，支持 Secure Boot
- 提供 Windows 设置程序、USB 引导菜单（解锁/安装/卸载）与 Rust CLI

## 适用场景

- 在同一台游戏 PC 上运行本地 AI 工作负载（PyTorch/CUDA/WSL2）前解锁显卡
- 多 GPU 或无头（iGPU 显示）配置下部署
- 需在 Windows 睡眠唤醒后仍保持解锁状态的工作站

## 场景标签

 · 领域:系统工具/GPU 基础设施

## 证据(README 行号)

> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L20: - **Real AI Gains:** **FLUX.1-dev +64%** (`25.0s -> 15.2s`) and **MiniMax-H3 Video +36%** (`304s -> 223s`) on RTX 4
> L43: 3. **Verify & Tune in Windows:** Open the program again. It says if your card is unlocked, tests the speed and open

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 61 --> 279
    line [79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151, 159, 172, 208, 232, 261, 261]
```

2026-12-04 79 → 2027-01-02 261（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `85adba2a1e3e` · [字段定义](../../DATASET.md)*
