# vramcalculator/strata-gfx803

⭐ 55 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vramcalculator/strata-gfx803) · [官网](https://vramcalculator.com/strata-on-rx-580/) · 个人维护

**在 AMD RX 580 (gfx803) 上运行 Strata MoE 推理引擎的补丁与脚本集**

针对被 ROCm 7.1 拒绝的 AMD Polaris（RX 470-590）显卡，提供 Strata MoE 推理引擎的 gfx803 补丁构建、启动脚本与官方 Web UI 打包（引擎 v0.2.47）。以 GitHub Releases 分发 tar 包与就地更新脚本，附带自研 Polaris prefill/decode 内核（Q4_K/Q5_K 等格式）、DFlash2 支持修复、PCIe 链路检测脚本，并在单一测试机上按版本记录 prefill/decode tok/s、专家缓存与质量门（48 题）的测量结果。仅在 Linux x86_64 验证，Windows 另有社区构建说明。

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

- gfx803 补丁构建含自研 Polaris prefill/decode 内核（kq803/prod803 等）
- 提供官方 Web UI 打包（start-strata-ui.sh，端口 8791）与 Performance/Normal 模式切换
- 支持 MTP 与 Q4_0 DFlash2 两种草稿方式，DFlash2 限单卡
- 按版本目录（results/0247-native 等）提供基准摘要与脱敏日志

## 适用场景

- 在 RX 580 8 GB 上运行 Qwen 4 35B-A3B 等 MoE 模型
- 在 ROCm 不再支持的旧款 Polaris 显卡上复现本地推理基准
- 通过 Web UI 在局域网内其他设备访问本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Strata, the hot-expert MoE inference engine **and its official web UI (now `0.2.47`)**, on an **AMD Radeon RX 58
> L50: curl -LO https://github.com/vramcalculator/strata-gfx803/releases/download/v0.7.1/strata-v0.2.47-gfx803-linux-x86_6
> L56: The interface opens at `http://127.0.0.1:8791/`. The Performance / Normal toggle is at the top of the page (Normal 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `374a030778e0` · [字段定义](../../DATASET.md)*
