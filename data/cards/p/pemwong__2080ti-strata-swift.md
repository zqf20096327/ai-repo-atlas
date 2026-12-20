# pemwong/2080ti-strata-swift

⭐ 4 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/pemwong/2080ti-strata-swift) · 个人维护 · 中文 README

**RTX 2080 Ti 22G 上 Strata×Swift 本地推理实测调优账本**

记录在显存改装至 22 GB 的 RTX 2080 Ti 上运行 Strata 推理引擎加载 Swift-1.5（Qwen3.8-Flash-Next IQ3_S GGUF）的实测数据：包含 13 组 A/B 基准结果、被采纳与被否决的调优参数、多轮 KV 复用对 TTFT 的影响、可复现的 sweep.py 驱动脚本与示例配置。作者反复标注每条结论的样本量与证据边界，声明数据仅来自单机单版本、不可外推。文档提供中英双语，仓库由其自身测量的本地模型栈在 agent 环境中端到端生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 组 A/B 实测数据与被采纳/被否决参数清单
- 多轮 KV 复用使长文档第二轮起 TTFT 下降约 88%
- sweep.py 可复现脚本（含端口预检与 CSV 追加）
- 每条结论标注样本量、混合效应与证据边界

## 适用场景

- 在改装 22G 显存的 2080 Ti 上调优 Strata 本地推理参数
- 复现或扩展同一栈上的 A/B 基准测试
- 参考防踩坑手册避免跨版本对比时的参数陷阱

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: > This repo collects **real A/B benchmark data (Nov 2026, up to 11-29)**, tuning verdicts, a reproduction script, a
> L19: > ⚠️ **This is a "ledger with numbers", not an extrapolable benchmark** — the headline gain carries an un-separated
> L27: This repo answers one concrete question: **how to tune this stack to a usable state on a consumer card modded to 22

## 星数曲线

```mermaid
xychart-beta
    title "pemwong/2080ti-strata-swift 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `11a7d8124c5e` · [字段定义](../../DATASET.md)*
