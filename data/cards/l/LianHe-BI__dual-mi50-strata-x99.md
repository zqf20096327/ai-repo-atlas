# LianHe-BI/dual-mi50-strata-x99

⭐ 9 · HTML · MIT · 推送 2026-12-03 · [GitHub](https://github.com/LianHe-BI/dual-mi50-strata-x99) · 个人维护 · 中文 README

**双路 MI50 + X99 约¥2800 本地推理整机复现包与部署指南**

基于 Niko1221/Strata v0.2.18 的全栈复现包：面向全新 Ubuntu 24.04 双路 AMD MI50 16GB（gfx906）主机，提供 BIOS 初始化、功耗风扇守护脚本、ROCm 7.14 容器、18 提交补丁源码构建、双档位运维切换、New API 网关与只读监控面板。附带 Qwen3.8-Flash-Next 256K 的实测基准（单客解码、并发、预填充、NVMe 回载）与功耗统计，通过 git clone 与分阶段安装器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 提交全量补丁的 Strata v0.2.18 源码构建与 rocBLAS 调优表
- mi50-guard.timer 每 60 秒锁定功耗墙与满速风扇
- tier-c-solo / tier-d-par2 双档位运维切换
- x99-monitor 只读监控面板与 new-api 网关模板

## 适用场景

- 在双路 MI50 + X99 平台上复现本地 256K 长上下文推理服务
- 按手册从全新 Ubuntu 逐步部署 ROCm 容器与推理引擎
- 参考实测基准与功耗数据评估这套整机配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: 基于上游开源推理引擎 **Niko1221/Strata**（锁定稳定版 `v0.2.18` / commit `6e38f588a`），面向**全新安装的 Ubuntu 24.04 LTS 双路 AMD Instinct MI5
> L68: |`install-fresh-ubuntu.sh`|分阶段安装器（`--preflight` / `--host` / `--container` / `--build` / `--services` / `--dry-run`
> L70: |`strata/`|基于 `Niko1221/Strata` `v0.2.18`（`6e38f588a`）的 18 提交全量补丁 `x99-p12-full-v1.0.patch`、196 行 rocBLAS 调优表、`expe

## 星数曲线

```mermaid
xychart-beta
    title "LianHe-BI/dual-mi50-strata-x99 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4 --> 10
    line [5, 6, 8, 9, 9]
```

2026-11-29 5 → 2026-12-04 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `559a10573eeb` · [字段定义](../../DATASET.md)*
