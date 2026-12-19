# bhanuprassad/lifefetch

⭐ 29 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/bhanuprassad/lifefetch) · [官网](https://bhanupilleti.dev/#projects) · 个人维护

**Linux/macOS CLI 工具：评估硬件寿命与本地 LLM/游戏运行能力**

Rust 编写的零依赖 CLI 二进制，读取系统硬件信息（DMI/SMBIOS、CPU、内存、GPU、电池）并生成 neofetch 风格或游戏 HUD 形式的报告；内置启发式 EOL 引擎，按 CPU 上市日期与机箱类型基线估算硬件剩余寿命。--caps 模式按显存池化情况对本地 LLM 模型（Q4_K_M/Q8 量化）在不同上下文长度下给出适配判定，并输出游戏分辨率/FPS 档位评分。支持 JSON 输出。估算为启发式结果，不等于厂商保修或 SMART 故障预测。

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

- 零依赖纯 Rust 二进制，无需 sudo 读取硬件信息
- 按 CPU 上市日期与机箱类型基线估算硬件 EOL 与剩余寿命
- --caps 模式对本地 LLM 模型给出 GPU/Hybrid/CPU 适配判定
- 同厂商多 GPU 显存池化与每卡开销估算

## 适用场景

- 买显卡/内存前先查看本机能跑哪些量化模型
- 检查笔记本电池健康度与硬件剩余寿命
- 以游戏 HUD 风格展示系统信息

## 场景标签

 · 领域:系统工具/硬件信息

## 证据(README 行号)

> L3: A fast, zero-dependency, gaming-HUD & neofetch-style CLI binary written in Rust that inspects your system's hardware
> L129: - **Gaming & Local AI/LLM Capabilities (`--caps`, `--context`)**: Scores gaming resolution/FPS tier and computes p

## 星数曲线

```mermaid
xychart-beta
    title "bhanuprassad/lifefetch 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 31
    line [6, 24, 27, 28, 29, 28, 29]
```

2026-12-12 6 → 2026-12-19 29（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `697ec454ee8c` · [字段定义](../../DATASET.md)*
