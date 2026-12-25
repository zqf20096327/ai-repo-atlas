# vramcalculator/strata-gfx803

⭐ 24 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/qwen-4-35b-rx-580-8gb/) · 个人维护

**在 AMD RX 580 8GB 上运行 Strata MoE 推理引擎的社区移植**

针对 Strata（热专家 MoE 推理引擎）不支持的 AMD Polaris gfx803 架构提供的社区移植与补丁集：在 RX 580 8 GB 上运行 Qwen 4 35B-A3B，提供补丁、脚本、复现步骤与实测数据。发布包捆绑 ROCm gfx803 运行时与内置 ld-linux/C 运行时，声称零宿主库依赖，可在多个发行版直接解压运行，无需 Docker 与系统级 ROCm。README 详细记录了不同量化格式的 decode/prefill 速度、显存/内存占用、与 llama.cpp Vulkan 的对照数据及正确性验证。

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

- 为 gfx803（RX 470-590）提供 Strata 移植补丁与脚本
- 123 MB 免 Docker 独立运行时，捆绑 332 MB ROCm gfx803 运行库，零宿主 .so 依赖
- 提供 OpenAI/Anthropic 兼容 server 模式（含 tool calling 与弹性 CPU vision）
- 附多组实测基准日志（tok/s、VRAM/RAM 峰值、贪心 token 一致性验证）

## 适用场景

- 让闲置的 RX 580 8GB 显卡本地运行 MoE 大模型推理
- 在 Linux 上免 Docker 部署 Strata 推理服务并通过 LAN 提供给编码 agent
- 复现或扩展 Polaris 老卡上的 LLM 推理实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Strata, the hot-expert MoE inference engine, on an **AMD Radeon RX 580 8 GB**:
> L18: You do not need Docker, a system ROCm install, or Ubuntu 26.04. Release `v0.1.0` bundles **Strata `v0.2.30` (`engin

## 星数曲线

```mermaid
xychart-beta
    title "vramcalculator/strata-gfx803 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 26
    line [3, 9, 10, 14, 15, 19, 21, 24]
```

2026-12-14 3 → 2026-12-25 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `dc8716145767` · [字段定义](../../DATASET.md)*
