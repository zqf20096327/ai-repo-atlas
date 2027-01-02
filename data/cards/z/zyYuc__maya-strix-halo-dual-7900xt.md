# zyYuc/maya-strix-halo-dual-7900xt

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zyYuc/maya-strix-halo-dual-7900xt) · 个人维护 · 中文 README

**在 Strix Halo+双 7900 XT 上运行 DeepSeek 的配置配方与基准**

记录在 FEVM FAEX1 迷你主机（Ryzen AI Max+ 395 / 128GB 统一内存）外接双 OCuLink RX 7900 XT 上运行 DeepSeek-V4.1-Flash-1214 EXL3 量化模型的复现配置：提供 5K–120K 上下文冷暖态 Prefill/Decode 吞吐表、真实代码库压测、Turbo 档位速度-质量帕累托数据、宿主机功耗/风扇策略脚本，以及已提交上游 project-maya 的优化项 PR 清单与无效方向记录（DEAD-ENDS）。面向拥有同款硬件、想复现本地大模型推理的用户；不提供通用安装包，脚本与数据为 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双口径基准：循环模板长文与高唯一度真实代码库压测
- 120K 冷暖态 Prefill 1,724 tok/s / Decode ~107 tok/s 实测数据表
- Turbo 档位速度-质量帕累托指标（PPL、Mean KL、Top-1）
- 宿主机功耗/OCuLink 锁定/风扇策略脚本与上游 PR 记录

## 适用场景

- 在 Strix Halo 外接双 7900 XT 硬件上复现该模型推理配置
- 参考实测基准评估本地 MoE 大模型的吞吐与质量权衡
- 为 project-maya 上游提供优化项或验证已提交 PR

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L14: 本仓库基于 **Project Maya**（`ROCm 10.2.0`），记录 **FEVM FAEX1（Ryzen AI Max+ 395 / 128 GB LPDDR5x）+ 2 × RX 7900 XT 20 GB（OCu
> L22: 使用带递增编号的循环工程模板（token 8-gram 唯一度 `0.038–0.179`），强制 `reused=0`，每档在 `5% / 25% / 50% / 75% / 95%` 埋入 5 个随机暗号。测试环境：`maya
> L66: 完整阶段 B 长文原始数据及复现方法见 `docs/BENCHMARKS.md`。

## 星数曲线

```mermaid
xychart-beta
    title "zyYuc/maya-strix-halo-dual-7900xt 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a16f6a11a589` · [字段定义](../../DATASET.md)*
