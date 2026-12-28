# BrightRaider/universal-gpu-unlock

⭐ 172 · C · GPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/BrightRaider/universal-gpu-unlock) · [官网](https://www.igorslab.de/community/threads/community-projekt-universal-1-klick-uefi-booter-ada-4090-rate-limiter-unlock-40-tensor-compute-212-tflops-%E2%80%93-ram-only-kein-vbios-flash.15158/) · 个人维护 · 中文 README

**RTX 20/30/40 显卡 UEFI 预启动 AI 算力解锁工具**

在系统启动前的 UEFI 阶段解除 NVIDIA GeForce 卡上 FP16/BF16 张量运算降速限制，不做 VBIOS 刷写、改动仅存于内存，关机后恢复出厂状态。支持 Windows 睡眠（S3）后保持解锁（RTX 30/40）、免 U 盘 ESP 自启动、Secure Boot 密钥追加方案，覆盖单卡与多卡、Intel/AMD 平台及笔记本。提供 Windows 设置程序、速度测试与 Dashboard，附 Rust CLI。支持机型覆盖 RTX 20–40 系列（Blackwell 不支持），作者声明为个人项目、使用风险自担。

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

- 预启动 UEFI 解锁，RAM-only 不写 VBIOS，关机即恢复原状
- Windows S3 睡眠后保持解锁（RTX 30/40），免 U 盘 ESP 自启动
- Secure Boot 密钥追加方案，经 Riot Vanguard 反作弊测试
- 附带速度测试、Dashboard 与状态检查 CLI

## 适用场景

- 在 GeForce 卡上跑 ComfyUI/FLUX 出图前解除算力限制
- 本地跑 LLM 前提升 prefill 吞吐
- 游戏与本地 AI 共用一台机器时只改 AI 侧速度

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L17: I built Universal GPU Unlock as a PC gamer who runs local AI on the same machine. NVIDIA slows down AI matrix math 
> L21: - **Made for Windows, Works With Linux:** The unlock runs before any operating system. One small program sets every

## 星数曲线

```mermaid
xychart-beta
    title "BrightRaider/universal-gpu-unlock 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 47 --> 183
    line [58, 67, 72, 79, 84, 89, 92, 97, 100, 104, 105, 112, 117, 122, 125, 128, 132, 136, 142, 144, 147, 151, 159, 172]
```

2026-11-29 58 → 2026-12-28 172（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d4bf01d36231` · [字段定义](../../DATASET.md)*
