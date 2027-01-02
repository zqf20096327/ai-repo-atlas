# BrightRaider/universal-gpu-unlock

⭐ 287 · Rust · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**UEFI 开机前解锁 RTX 20/30/40 的 AI 算力限制**

在操作系统启动前运行的 UEFI 工具，针对 NVIDIA GeForce RTX 40（Ada）、RTX 30（Ampere）与 RTX 20（Turing）显卡，恢复被限制的 FP16/BF16 张量运算速率。提供 Windows 程序完成设置与测速，支持免 U 盘的 ESP 自动启动、U 盘引导解锁、ACPI S3 睡眠后保持解锁（RTX 30/40）、Secure Boot 与多 GPU 场景，附 Rust 编写的 CLI。不刷写 VBIOS，不做对卡的永久更改。Dashboard 需 64 位 Python 3.10–3.13。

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

- 开机前解锁，不刷写 VBIOS、无需 USB、无永久更改
- ACPI S3 睡眠后自动保持解锁（Ada/Ampere）
- 免 U 盘 ESP 自动启动，Secure Boot 可配置
- Rust CLI，仅内存运行

## 适用场景

- 同一台电脑既玩游戏又跑本地 AI，想恢复 FP16/BF16 速率
- RTX 4090/3060 等卡上加速 ComfyUI 出图
- 解锁后提升 LLM 本地推理吞吐
- 多 GPU 与无头（iGPU 显示）工作站配置

## 场景标签

 · 领域:系统工具/GPU 算力解锁

## 证据(README 行号)

> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L20: - **Real AI Gains:** **FLUX.1-dev +64%** (`25.0s -> 15.2s`) and **MiniMax-H3 Video +36%** (`304s -> 223s`) on RTX 4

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `57f5b8d01347` · [字段定义](../../DATASET.md)*
