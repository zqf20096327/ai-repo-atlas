# vramcalculator/strata-gfx803

⭐ 52 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/strata-on-rx-580/) · 个人维护

**让 AMD RX 580 等 Polaris 卡运行 Strata MoE 推理引擎的补丁与脚本集**

针对 Ubuntu ROCm 不支持的 AMD Polaris gfx803 显卡（RX 470-590），提供 Strata MoE 推理引擎的补丁、预编译二进制、启动脚本与实测数据，附带官方 Web UI 移植。用户下载 tar.gz 解压后即可在 RX 580 8 GB 上运行 Qwen 4 35B-A3B 等模型，支持 Performance/Normal 两种内核模式切换、PCIe 链路检查脚本，results/ 目录收录各版本的基准测试原始日志。硬件限制：实测环境为 i5-6600 + 16 GB RAM；部分 wave32 模型被明确标记为在 gfx803 上不可用。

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

- 提供 gfx803 预编译二进制与官方 Web UI 移植，无需 Docker、系统 ROCm 或宿主 Node.js/Python
- v0.6.0 为 Polaris 编写 prefill 内核（16-bit 矩阵、int8 专家、单遍注意力）
- Performance/Normal 双模式与逐项内核开关（STRATA_GFX803_GEMM/I8/ATTN）
- results/ 目录收录多版本基准原始日志与 OpenCode 长时间会话记录

## 适用场景

- 手头有 RX 470/480/570/580/590 显卡，想在本地运行 MoE 大模型
- 在无系统 ROCm 支持的 Polaris 卡上部署带 Web UI 的推理服务
- 复现或核查 gfx803 上的推理基准测试结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Strata, the hot-expert MoE inference engine **and its official web UI (now `0.2.42`)**, on an **AMD Radeon RX 58
> L119: Release `v0.5.0` rebases `strata-gfx803` onto **Strata `v0.2.37`** (Qwen 4 engine `0.1.89`, `strata-q36 0.1.89`, C
> L162:  - **Hermetic `env -i` boot:** zero host Node/Python/ROCm libraries needed; detects `AMD Radeon RX 470 / 480 / 570

## 星数曲线

```mermaid
xychart-beta
    title "vramcalculator/strata-gfx803 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 56
    line [3, 9, 10, 14, 15, 19, 21, 24, 26, 29, 31, 39, 46, 52]
```

2026-12-14 3 → 2027-01-01 52（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d26291632d01` · [字段定义](../../DATASET.md)*
