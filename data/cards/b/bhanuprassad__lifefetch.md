# bhanuprassad/lifefetch

⭐ 30 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bhanuprassad/lifefetch) · [官网](https://bhanupilleti.dev/#projects) · 个人维护

**Rust CLI：估算硬件年龄与可运行的本地 AI 模型**

以 neofetch 风格呈现硬件信息的 Rust CLI：读取 CPU/内存/GPU/电池等硬件数据，对照内置的 CPU 发布日期表与寿命基线（台式 9 年、笔记本 6 年等）估算硬件年代与物理损耗；`--caps` 模式给出游戏分辨率/FPS 档位评分，并按 Q4_K_M/Q8 量化与上下文长度估算本地 LLM 的显存/内存适配判定与带宽估算。支持 Linux 与 macOS，无外部 Rust crate，输出 HUD 或 JSON。模型目录来自内嵌 models.json，可自定义或更新。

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

- `--caps` 按 Q4_K_M/Q8 与上下文长度输出 LLM 显存适配判定（GPU/Hybrid/CPU/No Fit）
- 读取 DMI/SMBIOS、sysctl、ioreg 等系统接口，无 sudo、零外部 crate
- 硬件年代与物理磨损分离估算，含电池健康度与循环数
- JSON 输出完整 13 档模型目录，目录可自定义或在线更新

## 适用场景

- 买卡/装机前查这套硬件大概能跑哪些本地大模型
- 看老机器的硬件年代、损耗和还能干什么活
- 给 llm 选型估算不同上下文长度下的显存/内存占用

## 场景标签

 · 领域:系统工具/硬件信息

## 证据(README 行号)

> L5: A tiny Rust CLI that reveals your hardware's era, gaming potential and which local AI models it can run. Built for L
> L107: - **Gaming & Local AI/LLM Capabilities (`--caps`, `--context`)**: Scores gaming resolution/FPS tier and computes p
> L100:  - **Linux**: Reads DMI/SMBIOS (`sys_vendor`, `product_name`, `bios_date`), CPU (`/proc/cpuinfo`), Memory (`/proc/

## 星数曲线

```mermaid
xychart-beta
    title "bhanuprassad/lifefetch 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 4 --> 32
    line [6, 24, 27, 28, 29, 28, 29, 30, 30]
```

2026-12-12 6 → 2026-12-23 30（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1dde9b3c1c90` · [字段定义](../../DATASET.md)*
