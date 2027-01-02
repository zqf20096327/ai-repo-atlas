# vramcalculator/strata-gfx803

⭐ 52 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/strata-on-rx-580/) · 个人维护

**让 AMD RX 580 等 Polaris 卡跑 Strata MoE 推理引擎与官方 Web UI**

为 AMD Polaris（RX 470/480/570/580/590，gfx803）显卡移植的 Strata MoE 推理引擎补丁与发行包：提供预编译 gfx803 二进制、启动脚本、官方 Web UI（0.2.47），支持 Qwen 4 35B-A3B、Inkling 2 Mini 等模型，包含自研 Polaris prefill/decode 内核、DFlash2 与 MTP 草稿方案，附各版本的基准数据、日志与 48 题质量检查。以 Linux tar 包发布，另有就地更新补丁脚本与 PCIe 链路检查脚本。硬件以 RX 580 8 GB + i5-6600 实测为主，双卡仅 MTP 路径可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 gfx803 二进制与启动脚本，直接在 ROCm 拒绝的 Polaris 卡上运行 Strata
- 自研 Polaris 16-bit/int8 prefill 内核与 decode 内核（Q4_K/Q5_K 等）
- 官方 Web UI 集成，含 Performance/Normal 内核开关
- 按版本归档的基准数据、脱敏日志与 48 题质量检查结果

## 适用场景

- 在 RX 580 8 GB 本地运行 35B 级 MoE 模型
- 复现或验证 Polaris 卡上的推理基准数字
- 排查 Polaris 上的 GPU 挂起、PCIe 链路与 VRAM 预留问题

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # strata-gfx803: Multi-Model Strata + Official Web UI on AMD Polaris (RX 470 / 480 / 570 / 580 / 590)
> L3: Run Strata, the hot-expert MoE inference engine **and its official web UI (now `0.2.47`)**, on an **AMD Radeon RX 58
> L4: a card that Ubuntu's ROCm 7.1 refuses and that Strata does not list. Live-verified with **Qwen 4 35B-A3B**,

## 星数曲线

```mermaid
xychart-beta
    title "vramcalculator/strata-gfx803 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 56
    line [3, 9, 10, 14, 15, 19, 21, 24, 26, 29, 31, 39, 46, 52, 52]
```

2026-12-14 3 → 2027-01-02 52（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08327ac47fc0` · [字段定义](../../DATASET.md)*
