# ronitgupta138/Aero-Linux

⭐ 76 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ronitgupta138/Aero-Linux) · [官网](https://ronitgupta138.github.io/Aero-Linux/) · 个人维护

**面向系统与本地 AI 开发者的轻量 Linux 发行版**

基于 Debian/Cinnamon 的开发者 Linux 发行版，主打低内存占用（自称空闲约 312MB）与动态 zRAM ZSTD 内存压缩；提供 `aero` CLI 与 59 个 GTK3 图形管理工具，覆盖系统诊断、电源阈值、防火墙、Docker 管理等。AI 部分通过 `aero ai` 命令一键以 Ollama 与 Docker 运行本地模型（如 deepseek-r1:8b），并提供离线模型管理器与 VRAM 估算 GUI。提供 curl 安装脚本与本地源码构建 Live ISO 两条路径，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 空闲内存自称约 312MB，动态 zRAM ZSTD 压缩（约 2.8:1）
- `aero ai` 一键运行 Ollama 本地模型，自动配置 NVIDIA CUDA / AMD ROCm
- 59 个零终端 GTK3 图形管理工具与 25+ `aero` 子命令
- ACPI 电池充电阈值控制与多档风扇曲线

## 适用场景

- 为系统/后端开发搭建轻量 Linux 桌面环境
- 在本地笔记本一键运行 LLM 推理
- 图形化管理 Docker、防火墙、SSH 等开发基础设施
- 延长笔记本电池健康（充电上限与风扇策略）

## 场景标签

 · 领域:操作系统/开发者工具

## 证据(README 行号)

> L29: *Engineered for systems programmers, backend engineers, and local AI builders. Sub-350MB idle footprint, dynamic in
> L64: ### 3. 🤖 Native Local AI Stack (`aero ai`)
> L65: 1-click local model serving with Ollama and Docker. Running `aero ai run deepseek-r1:8b` serves local reasoning mod

## 星数曲线

```mermaid
xychart-beta
    title "ronitgupta138/Aero-Linux 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-23", "2026-12-28"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-29 74 → 2026-12-28 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `062b4da4056d` · [字段定义](../../DATASET.md)*
