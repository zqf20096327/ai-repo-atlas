# stopcrim007-dot/strata-qwen4-gfx906-ubuntu26-guide

⭐ 7 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/stopcrim007-dot/strata-qwen4-gfx906-ubuntu26-guide) · [官网](https://strata-manager.cosfoc.com/docs/community-gfx906.en) · 个人维护

**在双 MI50 (gfx906) 上运行 Strata+Qwen4-35B-A3B 的实操手册**

一份逐步骤的部署指南（runbook），描述在 Ubuntu 26.04 主机、Distrobox 容器内的 ROCm 6.0.2 环境下，从源码构建 Strata 推理引擎（gfx906 补丁）、下载 Qwen4-35B-A3B UD-Q4_K_XL 权重、制作模型/MTP/MTP drafter/专家配置包、配置 GPU 视觉编码器与 Strata Manager 卡片的全流程。作者记录了 150 次生成的遥测数据（decode P50 63.0 / P95 85.2 tok/s，131K 上下文），并说明该指南被上游 Strata Manager 文档收录（PR #279）。面向拥有 Vega 20 架构 AMD GPU 并希望在本地运行该模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gfx906 源码构建补丁（5 个文件）与分步构建命令
- Qwen4-35B-A3B UD-Q4_K_XL 完整驻留 32 GB HBM2，131K 上下文（--kv q4_0）
- 原生 MTP drafter 与 GPU HIP 视觉编码器（strata-vision-hip）
- 实测遥测：150 次生成，decode P50 63.0 / P95 85.2 tok/s

## 适用场景

- 在双 MI50 / Radeon VII 等 gfx906 显卡上本地部署 Qwen4-35B-A3B
- 从源码为 gfx906 构建 Strata 引擎并应用补丁
- 迁移旧版 Qwen3.8 指南的运行环境到新模型栈

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L12: A practical runbook for running the **Strata** stack (custom `gfx906` build) with the **Qwen4-35B-A3B (UD-Q4_K_XL)*
> L56: ## Step-by-step installation
> L102: ### Step 2. Clone Strata and build for `gfx906`

## 星数曲线

```mermaid
xychart-beta
    title "stopcrim007-dot/strata-qwen4-gfx906-ubuntu26-guide 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-12 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `44a6ffd4b640` · [字段定义](../../DATASET.md)*
