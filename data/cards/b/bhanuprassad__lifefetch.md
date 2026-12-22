# bhanuprassad/lifefetch

⭐ 30 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/bhanuprassad/lifefetch) · [官网](https://bhanupilleti.dev/#projects) · 个人维护

**Rust CLI：估算硬件年龄、游戏与本地 AI 模型运行能力**

以 neofetch 风格输出硬件信息的 Rust CLI：读取 Linux/macOS 系统探测数据，按内置 CPU 世代表与 BIOS 日期交叉核对估算硬件出生日期，结合机箱类型的寿命基线与电池实测磨损给出生命周期阶段；`--caps` 模式按 GPU 分项打游戏分辨率档位，并按选定上下文长度估算各模型在 Q4_K_M/Q8 量化下的显存/内存占用与适配判定（GPU/Hybrid/CPU/No Fit）。支持 JSON 输出、多 GPU 同厂商显存池化估算。提供预编译二进制与多种包管理安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 DMI/SMBIOS、sysctl 等系统数据生成硬件时代与磨损报告
- --caps 按上下文长度估算本地 LLM 量化模型的显存/内存适配判定
- 同厂商离散 GPU 显存池化估算，含跨卡开销模型
- 支持 JSON 输出与 Apple Silicon 统一内存预算参数

## 适用场景

- 装机或购买前评估本机能否在本地跑某个量化模型
- 查看老设备的电池磨损与剩余生命周期估算
- 以 neofetch 风格展示硬件规格与游戏能力档位

## 场景标签

 · 领域:系统工具/硬件评估

## 证据(README 行号)

> L5: A tiny Rust CLI that reveals your hardware's era, gaming potential and which local AI models it can run. Built for L
> L106: - **Gaming & Local AI/LLM Capabilities (`--caps`, `--context`)**: Scores gaming resolution/FPS tier and computes p

## 星数曲线

```mermaid
xychart-beta
    title "bhanuprassad/lifefetch 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 32
    line [6, 24, 27, 28, 29, 28, 29, 30, 30]
```

2026-12-12 6 → 2026-12-22 30（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4b39fe9d0694` · [字段定义](../../DATASET.md)*
