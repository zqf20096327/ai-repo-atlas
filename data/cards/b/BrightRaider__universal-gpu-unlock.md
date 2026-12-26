# BrightRaider/universal-gpu-unlock

⭐ 159 · C · GPL-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**RTX 20/30/40 GPU 的 UEFI 预启动 Tensor Core 解锁工具**

在操作系统启动前于 UEFI 阶段解锁 NVIDIA GeForce RTX 40/30/20 系列卡上被限制的 FP16/BF16 张量计算速率。以 Windows 程序设置、UEFI 引导执行、RAM-only 方式运行，不写入 VBIOS，关机后恢复出厂状态。支持 ACPI S3 睡眠后保持解锁（RTX 30/40）、免 U 盘的 ESP 自动引导、Secure Boot 密钥添加、多 GPU，并提供 Rust CLI 与速度测试、Dashboard。面向在同一台 PC 上玩游戏并运行本地 AI 的用户。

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

- RAM-only 解锁，不刷写 VBIOS，关机恢复出厂状态
- 支持 Windows 睡眠（S3）后保持解锁（RTX 30/40）
- 免 U 盘 ESP 自动引导，Secure Boot 可通过添加密钥保留
- 多 GPU、Intel/AMD 平台、笔记本支持，附速度测试与 Dashboard

## 适用场景

- 在同一台 Windows PC 上玩游戏并运行本地 AI（ComfyUI/LLM）
- 多卡环境同时解锁多块 RTX GPU
- 不希望对显卡做永久修改的场景

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L48: ## Supported Hardware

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d9267c74daa9` · [字段定义](../../DATASET.md)*
