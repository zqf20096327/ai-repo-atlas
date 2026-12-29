# BrightRaider/universal-gpu-unlock

⭐ 172 · C · GPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护

**为 RTX 20/30/40 显卡在启动前解锁 Tensor 算力限制的工具**

一个 UEFI 预启动阶段的 GPU 算力解锁工具，面向在 GeForce RTX 20/30/40 显卡上运行本地 AI 负载的用户。通过 RAM-only 方式修改（不刷写 VBIOS），在操作系统启动前解除 FP16/BF16 降速限制；支持 ACPI S3 睡眠后保持解锁（Ada/Ampere）、免 U 盘 ESP 自动启动、Secure Boot 配置、多 GPU 与 Rust CLI。提供 Windows 安装程序与 U 盘启动两种路径，附带的测速工具用于验证效果。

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

- 预启动 UEFI 解锁，RAM-only 运行，不写 VBIOS、关机恢复原状
- 支持 ACPI S3 睡眠后自动重新解锁（RTX 30/40，单卡与多卡）
- 免 U 盘 ESP 自动启动与 Secure Boot 密钥追加方式
- Rust CLI 与 Dashboard 测速/状态检查

## 适用场景

- 在 GeForce 卡上跑 ComfyUI 出图前先解锁算力
- 本地部署 LLM 推理时提升 FP16/BF16 吞吐
- 同一台 PC 既玩游戏又跑本地 AI 的用户

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Pre-boot UEFI Tensor Core unlocker for NVIDIA RTX 40 (Ada), RTX 30 (Ampere) & RTX 20 (Turing) GPUs.
> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L19: - **Survives Windows Sleep (S3, RTX 30/40):** As far as I know, this is the only unlock for Windows that does. It u

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 47 --> 183
    line [58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151, 159, 172, 172]
```

2026-11-30 58 → 2026-12-29 172（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e25fa59ea798` · [字段定义](../../DATASET.md)*
