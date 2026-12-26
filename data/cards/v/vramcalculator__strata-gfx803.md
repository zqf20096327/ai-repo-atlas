# vramcalculator/strata-gfx803

⭐ 26 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/qwen-4-35b-rx-580-8gb/) · 个人维护

**让 Strata MoE 推理引擎与官方 Web UI 跑在 AMD RX 580 等 Polaris 老显卡上**

该项目提供补丁、预编译二进制与脚本，使 Strata MoE 推理引擎及其官方 0.2.37 Web UI 能在 ROCm 不再支持的 AMD Polaris（gfx803）RX 470–590 显卡上运行，附全流程复现脚本与三台机型上的实测基准数据（各版本的吞吐、上下文长度、token 一致性校验）。提供 297 MB 一体化 Linux bundle（含 UI、Node、ROCm 10.1 运行时与多个引擎），无需系统级 ROCm/Node/Python。限制：不支持的 wave32 模型被显式门控；长上下文全速需 32 GB+ 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个引擎补丁文件适配 gfx803，其中 4 个已被上游合并
- 一体化 Linux bundle 免依赖运行（hermetic env -i 启动，零宿主 Node/Python/ROCm）
- 附各版本 CLI 与 UI 实测基准原始日志（results/ 目录）
- 实时 amdgpu 硬件监控（VRAM、功耗、温度、PCIe 遥测）

## 适用场景

- 在 RX 580 8 GB 等旧卡上本地运行 35B-A3B 级 MoE 模型
- 复现或核对 gfx803 上的推理基准结果
- 通过局域网在无头模式下使用 Web UI 对话模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Strata, the hot-expert MoE inference engine **and its official `0.2.37` web UI**, on an **AMD Radeon RX 580 8 GB
> L55: # 1. Download and extract the all-in-one 297 MB Linux bundle (UI + Control 0.1.89 + Node + ROCm 10.1 + Polaris engi
> L63: No terminal commands, no Docker, no system ROCm, and no host Node.js or Python install required. Release `v0.4.0` p

## 星数曲线

```mermaid
xychart-beta
    title "vramcalculator/strata-gfx803 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 28
    line [3, 9, 10, 14, 15, 19, 21, 24, 26]
```

2026-12-14 3 → 2026-12-26 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d89b1fd64dab` · [字段定义](../../DATASET.md)*
