# BrightRaider/universal-gpu-unlock

⭐ 151 · C · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**RTX 20/30/40 显卡的 UEFI 开机前 Tensor 速率解锁工具**

在操作系统启动前通过 UEFI 层解锁 NVIDIA GeForce 卡被限制的 FP16/BF16→FP32 混合精度张量运算速率，仅写入内存、不刷写 VBIOS、关机即恢复原厂状态。通过 Setup.bat 制作 USB 启动盘执行，支持单次解锁、S3 睡眠后保持解锁（RTX 30/40）及安装开机驱动实现免 USB 自动解锁；附 Python Dashboard 做速度测试与功耗/频率调节，Rust CLI 提供只读状态检查。面向在本机跑本地 AI（图像生成、LLM）的游戏玩家。需 CSM 禁用、调整 Secure Boot 设置。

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

- 开机前 UEFI 层解锁，RAM-only 不写 VBIOS，关机恢复原厂
- ACPI S3 睡眠后保持解锁（Ada/Ampere），免 USB 的 ESP 自动开机解锁
- 支持 Secure Boot（可追加签名密钥）、多 GPU、Intel/AMD 平台与笔记本
- 提供 Python Dashboard 速度测试与 Rust CLI 只读状态检查

## 适用场景

- 同一台 PC 上玩游戏兼跑本地 AI 图像/视频生成时恢复完整 FP16/BF16 速率
- RTX 30/40 卡上做 LLM/扩散模型推理提速
- 多卡或无头（核显输出）工作站的 GPU 解锁部署

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L126: - **Good to know:** This is my private project. You use it at your own risk.

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 47 --> 160
    line [56, 58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151]
```

2026-11-27 56 → 2026-12-26 151（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `887ca332da37` · [字段定义](../../DATASET.md)*
