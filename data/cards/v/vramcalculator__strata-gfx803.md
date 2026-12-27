# vramcalculator/strata-gfx803

⭐ 29 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/qwen-4-35b-rx-580-8gb/) · 个人维护

**在 AMD RX 580 等 Polaris 显卡上运行 Strata MoE 推理引擎的补丁与脚本集**

针对 Ubuntu ROCm 不支持的 AMD Polaris gfx803 显卡（RX 470/480/570/580/590），提供 Strata MoE 推理引擎的补丁文件、预编译二进制与启动脚本，使其可在 RX 580 8 GB 上运行 Qwen 4 35B-A3B、Inkling 2 Mini、Qwen 3.8 Flash-Next 等模型，并附带官方 0.2.37 Web UI。发布内容为一体化 Linux 压缩包（内含 Node 与 ROCm 10.1 运行时），README 给出基准测试方法、原始日志目录、社区验证配置，以及未在 gfx803 上可用的模型清单限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预编译 gfx803 二进制与补丁（patches/ 目录，多版本 patch 文件）
- 三命令快速启动：一体化 Linux 压缩包内含 UI、Node 与 ROCm 10.1 运行时，无需宿主机 Python/Node/ROCm
- 附官方 Web UI（App 0.2.37 + Control 0.1.89）与 amdgpu 硬件监控
- 给出基准数据、原始日志目录与 512K 上下文社区配置（32 GB+ 内存）

## 适用场景

- 在 RX 580 等 Polaris 显卡上本地运行 Qwen 4 35B-A3B 等 MoE 模型
- 通过浏览器 Web UI 在局域网其他设备上访问本地推理服务
- 在旧款 AMD GPU 上复现基准测试结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Strata, the hot-expert MoE inference engine **and its official `0.2.37` web UI**, on an **AMD Radeon RX 580 8 GB
> L55: # 1. Download and extract the all-in-one 297 MB Linux bundle (UI + Control 0.1.89 + Node + ROCm 10.1 + Polaris engi
> L82:  - **Hermetic `env -i` boot:** zero host Node/Python/ROCm libraries needed; detects `AMD Radeon RX 470 / 480 / 570 

## 星数曲线

```mermaid
xychart-beta
    title "vramcalculator/strata-gfx803 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1 --> 31
    line [3, 9, 10, 14, 15, 19, 21, 24, 26, 29]
```

2026-12-14 3 → 2026-12-27 29（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5c33d1b85e7b` · [字段定义](../../DATASET.md)*
